# Infrastructure 및 배포 개발 기획서

> **작성일**: 2025-10-23
> **대상**: DevOps Engineer, Backend 개발자
> **기술 스택**: AWS (ECS, RDS, ElastiCache, S3, CloudFront), Docker, GitHub Actions
> **목표**: 고가용성 + 자동 스케일링 + 비용 최적화

---

## 📋 목차

1. [인프라 아키텍처](#인프라-아키텍처)
2. [AWS 리소스 구성](#aws-리소스-구성)
3. [Docker 컨테이너화](#docker-컨테이너화)
4. [CI/CD 파이프라인](#cicd-파이프라인)
5. [모니터링 및 로깅](#모니터링-및-로깅)
6. [보안 구성](#보안-구성)
7. [비용 최적화](#비용-최적화)
8. [장애 대응](#장애-대응)

---

## 인프라 아키텍처

### 전체 구성도

```
┌──────────────────────────────────────────────────────┐
│                   사용자 (토스앱)                      │
└────────────────┬─────────────────────────────────────┘
                 │
          ┌──────▼──────┐
          │ CloudFront  │ (CDN)
          └──────┬──────┘
                 │
    ┌────────────▼────────────┐
    │  Application Load       │
    │  Balancer (ALB)         │
    └─┬───────────────────┬───┘
      │                   │
┌─────▼─────┐       ┌────▼──────┐
│  Frontend │       │  Backend  │
│  (Next.js)│       │  (FastAPI)│
│  ECS      │       │  ECS      │
└───────────┘       └────┬──────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
   ┌────▼────┐     ┌────▼────┐     ┌────▼────┐
   │   RDS   │     │  Redis  │     │   S3    │
   │ PostgreSQL│    │ElastiCache│   │ (이미지) │
   └─────────┘     └─────────┘     └─────────┘

┌──────────────────────────────────────────────────────┐
│              Celery Worker (백그라운드)                │
│  - 데이터 수집 (Reddit, Twitter, Stocktwits)          │
│  - AI 처리 (번역, 요약, 감정 분석)                     │
└──────────────────────────────────────────────────────┘
```

### 환경 구분

| 환경 | 용도 | 인프라 |
|------|------|--------|
| **Development** | 로컬 개발 | Docker Compose |
| **Staging** | QA 테스트 | AWS ECS (소규모) |
| **Production** | 실서비스 | AWS ECS (고가용성) |

---

## AWS 리소스 구성

### 1. VPC 및 네트워크

```yaml
# Terraform 설정 예시
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "community-feed-vpc"
    Environment = var.environment
  }
}

# 서브넷 (가용 영역 2개)
resource "aws_subnet" "public_1" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "ap-northeast-2a"

  tags = { Name = "public-subnet-1" }
}

resource "aws_subnet" "public_2" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = "ap-northeast-2c"

  tags = { Name = "public-subnet-2" }
}

resource "aws_subnet" "private_1" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.11.0/24"
  availability_zone = "ap-northeast-2a"

  tags = { Name = "private-subnet-1" }
}

resource "aws_subnet" "private_2" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.12.0/24"
  availability_zone = "ap-northeast-2c"

  tags = { Name = "private-subnet-2" }
}
```

### 2. RDS (PostgreSQL 15)

```yaml
resource "aws_db_instance" "postgres" {
  identifier           = "community-feed-db"
  engine               = "postgres"
  engine_version       = "15.4"
  instance_class       = "db.t3.medium"  # 프로덕션: db.r6g.large
  allocated_storage    = 100             # 100GB
  storage_type         = "gp3"
  iops                 = 3000

  db_name  = "community_feed"
  username = "admin"
  password = var.db_password  # Secrets Manager

  multi_az               = true  # 고가용성
  backup_retention_period = 7   # 7일 백업
  backup_window          = "03:00-04:00"
  maintenance_window     = "mon:04:00-mon:05:00"

  vpc_security_group_ids = [aws_security_group.db.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name

  skip_final_snapshot = false
  final_snapshot_identifier = "community-feed-final-snapshot"

  tags = {
    Name = "community-feed-db"
    Environment = var.environment
  }
}
```

### 3. ElastiCache (Redis 7)

```yaml
resource "aws_elasticache_cluster" "redis" {
  cluster_id           = "community-feed-redis"
  engine               = "redis"
  engine_version       = "7.0"
  node_type            = "cache.t3.medium"  # 프로덕션: cache.r6g.large
  num_cache_nodes      = 1
  parameter_group_name = "default.redis7"
  port                 = 6379

  subnet_group_name    = aws_elasticache_subnet_group.main.name
  security_group_ids   = [aws_security_group.redis.id]

  # 자동 백업
  snapshot_retention_limit = 5
  snapshot_window         = "03:00-05:00"

  tags = {
    Name = "community-feed-redis"
    Environment = var.environment
  }
}
```

### 4. ECS (Fargate)

```yaml
# ECS 클러스터
resource "aws_ecs_cluster" "main" {
  name = "community-feed-cluster"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

# Backend 서비스
resource "aws_ecs_service" "backend" {
  name            = "backend-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.backend.arn
  desired_count   = 2  # 최소 2개 (고가용성)
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = [aws_subnet.private_1.id, aws_subnet.private_2.id]
    security_groups  = [aws_security_group.backend.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.backend.arn
    container_name   = "backend"
    container_port   = 8000
  }

  # 오토 스케일링
  depends_on = [aws_lb_listener.backend]
}

# 태스크 정의
resource "aws_ecs_task_definition" "backend" {
  family                   = "backend"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = "1024"  # 1 vCPU
  memory                   = "2048"  # 2GB RAM

  container_definitions = jsonencode([{
    name  = "backend"
    image = "${aws_ecr_repository.backend.repository_url}:latest"

    portMappings = [{
      containerPort = 8000
      protocol      = "tcp"
    }]

    environment = [
      { name = "ENV", value = "production" },
      { name = "DATABASE_URL", value = "postgresql://..." },
      { name = "REDIS_URL", value = "redis://..." },
    ]

    secrets = [
      { name = "OPENAI_API_KEY", valueFrom = "${aws_secretsmanager_secret.openai.arn}" },
      { name = "ANTHROPIC_API_KEY", valueFrom = "${aws_secretsmanager_secret.anthropic.arn}" },
    ]

    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = "/ecs/backend"
        "awslogs-region"        = "ap-northeast-2"
        "awslogs-stream-prefix" = "ecs"
      }
    }

    healthCheck = {
      command     = ["CMD-SHELL", "curl -f http://localhost:8000/api/health || exit 1"]
      interval    = 30
      timeout     = 5
      retries     = 3
      startPeriod = 60
    }
  }])
}
```

### 5. Application Load Balancer

```yaml
resource "aws_lb" "main" {
  name               = "community-feed-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = [aws_subnet.public_1.id, aws_subnet.public_2.id]

  enable_deletion_protection = true
  enable_http2               = true

  tags = {
    Name = "community-feed-alb"
  }
}

# HTTPS 리스너
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS-1-2-2017-01"
  certificate_arn   = aws_acm_certificate.main.arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.backend.arn
  }
}

# HTTP → HTTPS 리다이렉트
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"

  default_action {
    type = "redirect"
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}
```

### 6. CloudFront (CDN)

```yaml
resource "aws_cloudfront_distribution" "main" {
  enabled             = true
  is_ipv6_enabled     = true
  http_version        = "http2and3"
  price_class         = "PriceClass_200"  # 한국 포함

  origin {
    domain_name = aws_lb.main.dns_name
    origin_id   = "alb"

    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }

  # S3 이미지
  origin {
    domain_name = aws_s3_bucket.images.bucket_regional_domain_name
    origin_id   = "s3"

    s3_origin_config {
      origin_access_identity = aws_cloudfront_origin_access_identity.main.cloudfront_access_identity_path
    }
  }

  default_cache_behavior {
    target_origin_id       = "alb"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods         = ["GET", "HEAD"]

    forwarded_values {
      query_string = true
      cookies {
        forward = "all"
      }
    }

    min_ttl     = 0
    default_ttl = 3600
    max_ttl     = 86400
  }

  # 이미지 캐싱 (1일)
  ordered_cache_behavior {
    path_pattern     = "/images/*"
    target_origin_id = "s3"

    viewer_protocol_policy = "https-only"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]

    forwarded_values {
      query_string = false
      cookies {
        forward = "none"
      }
    }

    min_ttl     = 86400
    default_ttl = 86400
    max_ttl     = 31536000
  }

  restrictions {
    geo_restriction {
      restriction_type = "whitelist"
      locations        = ["KR"]  # 한국만
    }
  }

  viewer_certificate {
    acm_certificate_arn = aws_acm_certificate.main.arn
    ssl_support_method  = "sni-only"
  }
}
```

---

## Docker 컨테이너화

### 1. Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM python:3.11-slim

# 시스템 패키지
RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 작업 디렉토리
WORKDIR /app

# 의존성 설치
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 앱 코드 복사
COPY . .

# 헬스체크
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD curl -f http://localhost:8000/api/health || exit 1

# 포트 노출
EXPOSE 8000

# 실행
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

### 2. Frontend Dockerfile

```dockerfile
# frontend/Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app

# 의존성 설치
COPY package*.json ./
RUN npm ci

# 빌드
COPY . .
RUN npm run build

# 프로덕션 이미지
FROM node:20-alpine

WORKDIR /app

COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

EXPOSE 3000

CMD ["npm", "start"]
```

### 3. Celery Worker Dockerfile

```dockerfile
# backend/Dockerfile.worker
FROM python:3.11-slim

RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Celery worker 실행
CMD ["celery", "-A", "app.tasks.celery_app", "worker", "--loglevel=info", "--concurrency=4"]
```

### 4. Docker Compose (로컬 개발)

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: community_feed
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672"  # Management UI

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://admin:password@postgres:5432/community_feed
      REDIS_URL: redis://redis:6379/0
      CELERY_BROKER_URL: amqp://guest:guest@rabbitmq:5672//
    depends_on:
      - postgres
      - redis
      - rabbitmq
    volumes:
      - ./backend:/app

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_API_BASE_URL: http://backend:8000
    depends_on:
      - backend
    volumes:
      - ./frontend:/app
      - /app/node_modules

  celery_worker:
    build:
      context: ./backend
      dockerfile: Dockerfile.worker
    environment:
      DATABASE_URL: postgresql://admin:password@postgres:5432/community_feed
      REDIS_URL: redis://redis:6379/0
      CELERY_BROKER_URL: amqp://guest:guest@rabbitmq:5672//
    depends_on:
      - postgres
      - redis
      - rabbitmq
    volumes:
      - ./backend:/app

volumes:
  postgres_data:
  redis_data:
```

---

## CI/CD 파이프라인

### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY_BACKEND: community-feed/backend
  ECR_REPOSITORY_FRONTEND: community-feed/frontend
  ECS_SERVICE_BACKEND: backend-service
  ECS_SERVICE_FRONTEND: frontend-service
  ECS_CLUSTER: community-feed-cluster

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          cd backend
          pip install -r requirements.txt
          pip install -r requirements-dev.txt

      - name: Run tests
        run: |
          cd backend
          pytest tests/ --cov=app --cov-report=xml

      - name: Lint
        run: |
          cd backend
          flake8 app/
          black --check app/

  build-and-deploy-backend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build and push Backend image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          cd backend
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY_BACKEND:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY_BACKEND:$IMAGE_TAG
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY_BACKEND:$IMAGE_TAG \
                     $ECR_REGISTRY/$ECR_REPOSITORY_BACKEND:latest
          docker push $ECR_REGISTRY/$ECR_REPOSITORY_BACKEND:latest

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster $ECS_CLUSTER \
            --service $ECS_SERVICE_BACKEND \
            --force-new-deployment

      - name: Wait for deployment
        run: |
          aws ecs wait services-stable \
            --cluster $ECS_CLUSTER \
            --services $ECS_SERVICE_BACKEND

  build-and-deploy-frontend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build and push Frontend image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          cd frontend
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY_FRONTEND:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY_FRONTEND:$IMAGE_TAG
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY_FRONTEND:$IMAGE_TAG \
                     $ECR_REGISTRY/$ECR_REPOSITORY_FRONTEND:latest
          docker push $ECR_REGISTRY/$ECR_REPOSITORY_FRONTEND:latest

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster $ECS_CLUSTER \
            --service $ECS_SERVICE_FRONTEND \
            --force-new-deployment
```

---

## 모니터링 및 로깅

### CloudWatch 메트릭

```python
# 추적 메트릭
- ECS: CPU/Memory 사용률, 태스크 수
- ALB: 요청 수, 응답 시간, 5xx 에러율
- RDS: CPU, 연결 수, 스토리지
- Redis: CPU, 메모리, 캐시 히트율

# 알람 설정
- ECS CPU > 80% (5분)
- ALB 5xx > 5% (5분)
- RDS 연결 수 > 90% (5분)
- API 응답 시간 > 3초 (5분)
```

### 로그 수집

```yaml
# CloudWatch Logs 그룹
/ecs/backend
/ecs/frontend
/ecs/celery-worker
/lambda/data-collector

# 로그 보존: 30일
# 비용 최적화: S3로 아카이브 (90일 후)
```

---

## 🎯 PRD 기반 Infrastructure 요구사항

이 섹션은 **PRD (Product Requirements Document)**의 요구사항을 Infrastructure 관점에서 구현합니다.

### User Stories → Infrastructure Mapping

| User Story | Infrastructure Component | Priority |
|------------|-------------------------|----------|
| **Epic 1: 피드 조회 (US-1.1 ~ US-1.4)** |
| US-1.1: AI 번역된 게시물 읽기 | CloudFront CDN (빠른 로딩), ECS Auto Scaling (동시 접속) | P0 |
| US-1.2: 3줄 요약 보기 | Redis Cache (5-10분 TTL) | P0 |
| US-1.3: 감정 분석 보기 | ElastiCache (통계 캐싱), RDS Read Replica | P0 |
| US-1.4: 원문 링크 이동 | CloudFront (HTTPS 리다이렉트) | P0 |
| **Epic 2: 커뮤니티 소통 (US-2.1 ~ US-2.3)** |
| US-2.1: 댓글 작성 | RDS Multi-AZ (데이터 안전성), ECS Auto Scaling | P1 |
| US-2.2: 좋아요/싫어요 | Redis (실시간 집계), RDS (영구 저장) | P1 |
| US-2.3: 번역 피드백 | RDS (피드백 저장), CloudWatch (만족도 추적) | P1 |
| **Epic 3: 포트폴리오 연동 (US-3.1 ~ US-3.2)** |
| US-3.1: 증권사 연동 | VPC Private Subnet (보안), Secrets Manager (인증서 관리) | P1 |
| US-3.2: 맞춤 필터링 | ElastiCache (사용자 설정 캐싱) | P1 |
| **Epic 4: 푸시 알림 (US-4.1 ~ US-4.2)** |
| US-4.1: 실시간 푸시 | SNS (모바일 푸시), Lambda (이벤트 처리) | P1 |
| US-4.2: 알림 설정 | DynamoDB (사용자 설정), EventBridge (스케줄링) | P1 |
| **Epic 5: 유료 구독 (US-5.1)** |
| US-5.1: 프리미엄 구독 | RDS (결제 내역), CloudWatch (사용량 추적) | P2 |

---

### NFR-1: Performance Requirements

**목표**:
- FCP (First Contentful Paint) < 1.5초
- LCP (Largest Contentful Paint) < 2.5초
- API p95 응답 시간 < 500ms
- AI 번역 평균 3초 이내

#### 1.1 CloudFront CDN 최적화

```yaml
# terraform/cloudfront.tf

resource "aws_cloudfront_distribution" "main" {
  enabled             = true
  is_ipv6_enabled     = true
  http_version        = "http2and3"  # HTTP/3 지원 (성능 향상)
  price_class         = "PriceClass_200"  # 아시아-태평양 포함

  # Origin: ALB
  origin {
    domain_name = aws_lb.main.dns_name
    origin_id   = "alb"

    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]

      # NFR-1: 응답 시간 최적화
      origin_read_timeout      = 60
      origin_keepalive_timeout = 5
    }

    # Origin Shield (서울 리전)
    origin_shield {
      enabled              = true
      origin_shield_region = "ap-northeast-2"
    }
  }

  # Origin: S3 (이미지)
  origin {
    domain_name = aws_s3_bucket.images.bucket_regional_domain_name
    origin_id   = "s3"

    s3_origin_config {
      origin_access_identity = aws_cloudfront_origin_access_identity.main.cloudfront_access_identity_path
    }
  }

  # Default Cache Behavior (API)
  default_cache_behavior {
    target_origin_id       = "alb"
    viewer_protocol_policy = "redirect-to-https"
    compress               = true  # Gzip/Brotli 압축

    allowed_methods = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods  = ["GET", "HEAD", "OPTIONS"]

    # NFR-1: FCP < 1.5s → 캐싱 전략
    forwarded_values {
      query_string = true
      headers      = ["Authorization", "Accept-Language"]

      cookies {
        forward = "whitelist"
        whitelisted_names = ["session_id"]
      }
    }

    min_ttl     = 0
    default_ttl = 300    # 5분 (게시물 피드)
    max_ttl     = 3600   # 1시간
  }

  # 정적 자산 캐싱 (1년)
  ordered_cache_behavior {
    path_pattern     = "/_next/static/*"
    target_origin_id = "alb"

    viewer_protocol_policy = "https-only"
    compress               = true
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]

    forwarded_values {
      query_string = false
      cookies { forward = "none" }
    }

    min_ttl     = 31536000  # 1년
    default_ttl = 31536000
    max_ttl     = 31536000
  }

  # 이미지 캐싱 (1일)
  ordered_cache_behavior {
    path_pattern     = "/images/*"
    target_origin_id = "s3"

    viewer_protocol_policy = "https-only"
    compress               = true
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]

    forwarded_values {
      query_string = false
      cookies { forward = "none" }
    }

    min_ttl     = 86400
    default_ttl = 86400
    max_ttl     = 2592000  # 30일
  }

  # NFR-1: LCP < 2.5s → 지리적 제한 (한국 우선)
  restrictions {
    geo_restriction {
      restriction_type = "whitelist"
      locations        = ["KR"]
    }
  }

  viewer_certificate {
    acm_certificate_arn      = aws_acm_certificate.main.arn
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
  }

  # 성능 모니터링
  logging_config {
    bucket = aws_s3_bucket.logs.bucket_domain_name
    prefix = "cloudfront/"
  }

  tags = {
    Name = "community-feed-cdn"
    NFR  = "NFR-1 Performance"
  }
}
```

**Acceptance Criteria**:
- ✅ FCP < 1.5초: CloudFront Origin Shield + Gzip 압축
- ✅ LCP < 2.5초: 이미지 CDN 캐싱 (1일 TTL)
- ✅ API p95 < 500ms: Redis 캐싱 (5-10분 TTL)

#### 1.2 Redis Cache Strategy

```python
# backend/app/infrastructure/cache.py

"""
NFR-1: 성능 최적화를 위한 캐싱 전략

Acceptance Criteria:
- API p95 응답 시간 < 500ms
- 캐시 히트율 > 80%
- 캐시 워밍 (서버 시작 시)
"""

from typing import Any
import json
import redis.asyncio as redis
from app.core.config import settings


class CacheStrategy:
    """
    계층별 캐싱 전략
    """

    # NFR-1: 응답 시간 최적화
    CACHE_TTL = {
        "feed_posts": 300,           # 5분 (US-1.1 피드 목록)
        "post_detail": 600,          # 10분 (US-1.2 상세)
        "sentiment_stats": 600,      # 10분 (US-1.3 감정 통계)
        "user_portfolio": 1800,      # 30분 (US-3.2 포트폴리오)
        "subscription_status": 3600, # 1시간 (US-5.1 구독 상태)
    }

    def __init__(self):
        self.redis = redis.from_url(
            settings.REDIS_URL,
            encoding="utf-8",
            decode_responses=True,
            socket_connect_timeout=5,
            socket_timeout=5,
        )

    async def get_or_set(
        self,
        key: str,
        factory: callable,
        ttl: int,
    ) -> Any:
        """
        캐시 미스 시 factory 함수 실행 후 캐싱

        NFR-1: API p95 < 500ms
        """
        # 캐시 조회
        cached = await self.redis.get(key)
        if cached:
            return json.loads(cached)

        # 캐시 미스 → DB 조회
        value = await factory()

        # 캐싱 (TTL 설정)
        await self.redis.setex(
            key,
            ttl,
            json.dumps(value, default=str),
        )

        return value

    async def invalidate_pattern(self, pattern: str):
        """
        패턴 기반 캐시 무효화

        예: "feed:*" → 모든 피드 캐시 삭제
        """
        keys = []
        async for key in self.redis.scan_iter(match=pattern):
            keys.append(key)

        if keys:
            await self.redis.delete(*keys)


# 사용 예시
cache = CacheStrategy()

async def get_feed_posts(page: int = 1):
    """
    US-1.1: 피드 목록 (NFR-1: p95 < 500ms)
    """
    cache_key = f"feed:posts:page:{page}"

    return await cache.get_or_set(
        key=cache_key,
        factory=lambda: fetch_posts_from_db(page),
        ttl=CacheStrategy.CACHE_TTL["feed_posts"],
    )
```

#### 1.3 Database Connection Pooling

```python
# backend/app/infrastructure/database.py

"""
NFR-1: DB 연결 풀 최적화

Acceptance Criteria:
- DB 연결 대기 시간 < 100ms
- 최대 동시 연결 수 200개 (RDS db.r6g.large 기준)
"""

from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker
from app.core.config import settings


# NFR-1: 연결 풀 설정
engine = create_async_engine(
    settings.DATABASE_URL,
    echo=False,
    pool_size=20,           # 기본 연결 20개
    max_overflow=30,        # 최대 추가 연결 30개 (총 50개)
    pool_timeout=30,        # 연결 대기 시간 30초
    pool_recycle=3600,      # 1시간마다 연결 재생성 (RDS 타임아웃 방지)
    pool_pre_ping=True,     # 연결 검증 (끊긴 연결 감지)
    connect_args={
        "server_settings": {
            "application_name": "community-feed-backend",
        },
        "command_timeout": 60,
    },
)

AsyncSessionLocal = sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
)


async def get_db() -> AsyncSession:
    """
    DB 세션 의존성
    """
    async with AsyncSessionLocal() as session:
        yield session
```

---

### NFR-2: Scalability Requirements

**목표**:
- 동시 접속자 10,000명 이상 지원
- 자동 스케일링 (CPU 70% 기준)
- 데이터베이스 Read Replica 구성

#### 2.1 ECS Auto Scaling

```yaml
# terraform/ecs_autoscaling.tf

"""
NFR-2: ECS Auto Scaling 구성

Acceptance Criteria:
- 동시 접속자 10,000명 이상
- CPU 70% → 스케일 아웃
- CPU 30% → 스케일 인
- 최소 2개 태스크 (고가용성)
"""

# Backend Auto Scaling Target
resource "aws_appautoscaling_target" "backend" {
  max_capacity       = 10  # 최대 10개 태스크
  min_capacity       = 2   # 최소 2개 (고가용성)
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.backend.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

# CPU 기반 스케일링 (NFR-2)
resource "aws_appautoscaling_policy" "backend_cpu" {
  name               = "backend-cpu-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.backend.resource_id
  scalable_dimension = aws_appautoscaling_target.backend.scalable_dimension
  service_namespace  = aws_appautoscaling_target.backend.service_namespace

  target_tracking_scaling_policy_configuration {
    target_value = 70.0  # CPU 70%

    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }

    scale_in_cooldown  = 300  # 5분 (급격한 축소 방지)
    scale_out_cooldown = 60   # 1분 (빠른 확장)
  }
}

# 메모리 기반 스케일링 (보조)
resource "aws_appautoscaling_policy" "backend_memory" {
  name               = "backend-memory-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.backend.resource_id
  scalable_dimension = aws_appautoscaling_target.backend.scalable_dimension
  service_namespace  = aws_appautoscaling_target.backend.service_namespace

  target_tracking_scaling_policy_configuration {
    target_value = 80.0  # Memory 80%

    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageMemoryUtilization"
    }

    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}

# 요청 수 기반 스케일링 (보조)
resource "aws_appautoscaling_policy" "backend_requests" {
  name               = "backend-requests-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.backend.resource_id
  scalable_dimension = aws_appautoscaling_target.backend.scalable_dimension
  service_namespace  = aws_appautoscaling_target.backend.service_namespace

  target_tracking_scaling_policy_configuration {
    target_value = 1000.0  # 태스크당 1000 req/min

    predefined_metric_specification {
      predefined_metric_type = "ALBRequestCountPerTarget"
      resource_label         = "${aws_lb.main.arn_suffix}/${aws_lb_target_group.backend.arn_suffix}"
    }

    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}
```

**Acceptance Criteria**:
- ✅ 동시 접속자 10,000명: 최대 10개 태스크 × 1,000 req/task
- ✅ CPU 70% 스케일 아웃: Target Tracking 정책
- ✅ 최소 2개 태스크: 고가용성 보장

#### 2.2 RDS Read Replica

```yaml
# terraform/rds_replica.tf

"""
NFR-2: RDS Read Replica 구성

Acceptance Criteria:
- 읽기 워크로드 분산 (80% Read, 20% Write)
- 복제 지연 < 1초
- 자동 페일오버 (Multi-AZ)
"""

# Primary RDS Instance (Multi-AZ)
resource "aws_db_instance" "primary" {
  identifier           = "community-feed-db-primary"
  engine               = "postgres"
  engine_version       = "15.4"
  instance_class       = "db.r6g.large"  # 프로덕션
  allocated_storage    = 200             # 200GB
  storage_type         = "gp3"
  iops                 = 3000
  storage_throughput   = 125

  db_name  = "community_feed"
  username = "admin"
  password = var.db_password

  multi_az               = true  # NFR-2: 고가용성
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "mon:04:00-mon:05:00"

  vpc_security_group_ids = [aws_security_group.db.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name

  # 성능 모니터링
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  performance_insights_enabled    = true
  performance_insights_retention_period = 7

  tags = {
    Name = "community-feed-db-primary"
    Role = "Primary"
    NFR  = "NFR-2 Scalability"
  }
}

# Read Replica 1 (ap-northeast-2a)
resource "aws_db_instance" "replica_1" {
  identifier          = "community-feed-db-replica-1"
  replicate_source_db = aws_db_instance.primary.identifier

  instance_class = "db.r6g.large"

  # NFR-2: 복제 지연 < 1초
  publicly_accessible = false
  skip_final_snapshot = true

  # 성능 모니터링
  performance_insights_enabled = true

  tags = {
    Name = "community-feed-db-replica-1"
    Role = "ReadReplica"
    NFR  = "NFR-2 Scalability"
  }
}

# Read Replica 2 (ap-northeast-2c)
resource "aws_db_instance" "replica_2" {
  identifier          = "community-feed-db-replica-2"
  replicate_source_db = aws_db_instance.primary.identifier

  instance_class      = "db.r6g.large"
  availability_zone   = "ap-northeast-2c"

  publicly_accessible = false
  skip_final_snapshot = true

  performance_insights_enabled = true

  tags = {
    Name = "community-feed-db-replica-2"
    Role = "ReadReplica"
    NFR  = "NFR-2 Scalability"
  }
}
```

**Backend Read/Write Splitting**:

```python
# backend/app/infrastructure/database.py

"""
NFR-2: Read/Write Splitting

Acceptance Criteria:
- 읽기 쿼리 → Read Replica
- 쓰기 쿼리 → Primary
- 자동 라우팅
"""

from sqlalchemy.ext.asyncio import create_async_engine

# Primary (쓰기)
primary_engine = create_async_engine(
    settings.DATABASE_PRIMARY_URL,  # Primary RDS
    pool_size=20,
    max_overflow=30,
)

# Read Replica (읽기)
replica_engine = create_async_engine(
    settings.DATABASE_REPLICA_URL,  # Read Replica RDS
    pool_size=50,  # 읽기 워크로드가 더 많음 (80%)
    max_overflow=50,
)


async def get_db(read_only: bool = False):
    """
    NFR-2: 읽기/쓰기 분리

    Args:
        read_only: True → Read Replica, False → Primary
    """
    engine = replica_engine if read_only else primary_engine

    async with AsyncSession(engine) as session:
        yield session


# 사용 예시
@router.get("/posts")
async def get_posts(db: AsyncSession = Depends(lambda: get_db(read_only=True))):
    """
    US-1.1: 피드 목록 (읽기 전용 → Read Replica)
    """
    posts = await db.execute(select(Post).limit(20))
    return posts.scalars().all()


@router.post("/posts/{post_id}/like")
async def like_post(post_id: int, db: AsyncSession = Depends(lambda: get_db(read_only=False))):
    """
    US-2.2: 좋아요 (쓰기 → Primary)
    """
    post = await db.get(Post, post_id)
    post.likes += 1
    await db.commit()
    return {"likes": post.likes}
```

---

### NFR-3: Reliability Requirements

**목표**:
- 가용성 99.9% (연간 다운타임 < 8.76시간)
- MTTR (평균 복구 시간) < 30분
- 자동 헬스체크 및 복구

#### 3.1 Multi-AZ High Availability

```yaml
# terraform/high_availability.tf

"""
NFR-3: 고가용성 구성

Acceptance Criteria:
- 가용성 99.9%
- MTTR < 30분
- 자동 페일오버
"""

# ALB Health Check
resource "aws_lb_target_group" "backend" {
  name     = "backend-tg"
  port     = 8000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id
  target_type = "ip"

  # NFR-3: 헬스체크
  health_check {
    enabled             = true
    path                = "/api/health"
    protocol            = "HTTP"
    port                = "traffic-port"
    healthy_threshold   = 2   # 2번 성공 → 정상
    unhealthy_threshold = 3   # 3번 실패 → 비정상
    timeout             = 5   # 5초 타임아웃
    interval            = 30  # 30초마다 체크
    matcher             = "200"
  }

  # Deregistration Delay (연결 드레이닝)
  deregistration_delay = 30  # 30초 대기 후 제거

  tags = {
    Name = "backend-target-group"
    NFR  = "NFR-3 Reliability"
  }
}

# ECS Service (Multi-AZ)
resource "aws_ecs_service" "backend" {
  name            = "backend-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.backend.arn
  desired_count   = 2  # 최소 2개 (가용 영역 분산)
  launch_type     = "FARGATE"

  # NFR-3: Multi-AZ 배포
  network_configuration {
    subnets = [
      aws_subnet.private_1.id,  # ap-northeast-2a
      aws_subnet.private_2.id,  # ap-northeast-2c
    ]
    security_groups  = [aws_security_group.backend.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.backend.arn
    container_name   = "backend"
    container_port   = 8000
  }

  # NFR-3: 배포 전략 (Rolling Update)
  deployment_configuration {
    maximum_percent         = 200  # 새 태스크 먼저 시작
    minimum_healthy_percent = 100  # 기존 태스크 유지
  }

  # NFR-3: 자동 복구 (태스크 실패 시)
  enable_ecs_managed_tags = true
  propagate_tags          = "SERVICE"

  depends_on = [aws_lb_listener.https]
}
```

#### 3.2 Circuit Breaker Pattern

```python
# backend/app/infrastructure/circuit_breaker.py

"""
NFR-3: Circuit Breaker 패턴

Acceptance Criteria:
- 외부 API 장애 시 자동 차단
- MTTR < 30분 (빠른 복구)
- 헬스체크 기반 재시도
"""

import asyncio
from enum import Enum
from datetime import datetime, timedelta


class CircuitState(Enum):
    CLOSED = "closed"      # 정상 동작
    OPEN = "open"          # 차단 (장애 감지)
    HALF_OPEN = "half_open"  # 복구 시도


class CircuitBreaker:
    """
    NFR-3: 외부 API 장애 대응

    - OpenAI API, Anthropic API 장애 시 차단
    - 5회 연속 실패 → OPEN (차단)
    - 30초 후 HALF_OPEN (재시도)
    - 성공 시 CLOSED (복구)
    """

    def __init__(
        self,
        failure_threshold: int = 5,
        recovery_timeout: int = 30,
        success_threshold: int = 2,
    ):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.success_threshold = success_threshold

        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.success_count = 0
        self.last_failure_time = None

    async def call(self, func: callable, *args, **kwargs):
        """
        Circuit Breaker 적용 함수 호출
        """
        # OPEN 상태 → 차단
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
            else:
                raise Exception("Circuit breaker is OPEN (service unavailable)")

        try:
            result = await func(*args, **kwargs)
            self._on_success()
            return result

        except Exception as e:
            self._on_failure()
            raise e

    def _on_success(self):
        """성공 처리"""
        self.failure_count = 0

        if self.state == CircuitState.HALF_OPEN:
            self.success_count += 1
            if self.success_count >= self.success_threshold:
                self.state = CircuitState.CLOSED
                self.success_count = 0

    def _on_failure(self):
        """실패 처리"""
        self.failure_count += 1
        self.last_failure_time = datetime.now()

        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN

    def _should_attempt_reset(self) -> bool:
        """복구 시도 여부"""
        return (
            self.last_failure_time
            and datetime.now() - self.last_failure_time
            > timedelta(seconds=self.recovery_timeout)
        )


# 사용 예시
openai_circuit = CircuitBreaker(failure_threshold=5, recovery_timeout=30)

async def translate_with_circuit_breaker(text: str):
    """
    FR-1: AI 번역 (Circuit Breaker 적용)

    NFR-3: OpenAI API 장애 시 차단
    """
    try:
        return await openai_circuit.call(openai_api.translate, text)
    except Exception:
        # Fallback: 번역 실패 → 원문 반환
        return text
```

#### 3.3 Database Backup & Recovery

```yaml
# terraform/backup.tf

"""
NFR-3: 자동 백업 및 복구

Acceptance Criteria:
- RDS 자동 백업 (7일 보관)
- Point-in-Time Recovery (PITR)
- 백업 복구 시간 < 30분 (MTTR)
"""

# RDS 백업 설정
resource "aws_db_instance" "primary" {
  # ... (이전 설정)

  # NFR-3: 자동 백업
  backup_retention_period = 7  # 7일 보관
  backup_window          = "03:00-04:00"  # KST 12:00-13:00

  # Point-in-Time Recovery
  enabled_cloudwatch_logs_exports = ["postgresql"]

  # 스냅샷 복사 (재해 복구)
  copy_tags_to_snapshot = true

  # 삭제 방지
  deletion_protection = true
  skip_final_snapshot = false
  final_snapshot_identifier = "community-feed-final-${timestamp()}"
}

# 스냅샷 라이프사이클 (비용 최적화)
resource "aws_backup_plan" "rds" {
  name = "rds-backup-plan"

  rule {
    rule_name         = "daily_backup"
    target_vault_name = aws_backup_vault.main.name
    schedule          = "cron(0 3 * * ? *)"  # 매일 03:00 UTC

    lifecycle {
      delete_after = 30  # 30일 후 삭제
    }
  }

  rule {
    rule_name         = "weekly_backup"
    target_vault_name = aws_backup_vault.main.name
    schedule          = "cron(0 3 ? * 1 *)"  # 매주 월요일

    lifecycle {
      delete_after = 90  # 90일 후 삭제
    }
  }
}
```

---

### NFR-4: Security Requirements

**목표**:
- mTLS 인증 (Toss Securities API)
- 데이터 암호화 (전송/저장)
- WAF 및 DDoS 보호

#### 4.1 VPC Security Groups

```yaml
# terraform/security_groups.tf

"""
NFR-4: 보안 그룹 구성

Acceptance Criteria:
- Private Subnet (DB, Redis)
- Public Subnet (ALB만)
- mTLS 인증 (Toss API)
"""

# ALB Security Group
resource "aws_security_group" "alb" {
  name        = "alb-sg"
  description = "Security group for ALB"
  vpc_id      = aws_vpc.main.id

  # HTTPS 인바운드 (전체 허용)
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTPS from Internet"
  }

  # HTTP → HTTPS 리다이렉트
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTP redirect to HTTPS"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "alb-security-group"
    NFR  = "NFR-4 Security"
  }
}

# Backend Security Group
resource "aws_security_group" "backend" {
  name        = "backend-sg"
  description = "Security group for Backend ECS tasks"
  vpc_id      = aws_vpc.main.id

  # ALB → Backend
  ingress {
    from_port       = 8000
    to_port         = 8000
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
    description     = "Traffic from ALB"
  }

  # NFR-4: mTLS 아웃바운드 (Toss Securities API)
  egress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTPS to external APIs (mTLS)"
  }

  tags = {
    Name = "backend-security-group"
    NFR  = "NFR-4 Security"
  }
}

# RDS Security Group
resource "aws_security_group" "db" {
  name        = "db-sg"
  description = "Security group for RDS PostgreSQL"
  vpc_id      = aws_vpc.main.id

  # NFR-4: Private Subnet만 접근 가능
  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.backend.id]
    description     = "PostgreSQL from Backend"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "db-security-group"
    NFR  = "NFR-4 Security"
  }
}

# Redis Security Group
resource "aws_security_group" "redis" {
  name        = "redis-sg"
  description = "Security group for ElastiCache Redis"
  vpc_id      = aws_vpc.main.id

  # NFR-4: Private Subnet만 접근 가능
  ingress {
    from_port       = 6379
    to_port         = 6379
    protocol        = "tcp"
    security_groups = [aws_security_group.backend.id]
    description     = "Redis from Backend"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "redis-security-group"
    NFR  = "NFR-4 Security"
  }
}
```

#### 4.2 AWS Secrets Manager (mTLS 인증서)

```yaml
# terraform/secrets.tf

"""
NFR-4: mTLS 인증서 관리

Acceptance Criteria:
- 클라이언트 인증서 안전 저장
- 자동 회전 (90일)
- ECS 태스크 자동 주입
"""

# Toss Securities mTLS 인증서
resource "aws_secretsmanager_secret" "toss_client_cert" {
  name        = "toss/mtls/client-cert"
  description = "Toss Securities API mTLS client certificate"

  # NFR-4: 자동 회전 (90일)
  rotation_rules {
    automatically_after_days = 90
  }

  tags = {
    Name = "toss-mtls-cert"
    NFR  = "NFR-4 Security"
  }
}

resource "aws_secretsmanager_secret_version" "toss_client_cert" {
  secret_id = aws_secretsmanager_secret.toss_client_cert.id
  secret_string = jsonencode({
    client_cert = file("${path.module}/certs/client.crt")
    client_key  = file("${path.module}/certs/client.key")
    ca_cert     = file("${path.module}/certs/ca.crt")
  })
}

# OpenAI API Key
resource "aws_secretsmanager_secret" "openai" {
  name        = "openai/api-key"
  description = "OpenAI API Key for GPT-4 Turbo"

  tags = {
    Name = "openai-api-key"
    NFR  = "NFR-4 Security"
  }
}

# Anthropic API Key
resource "aws_secretsmanager_secret" "anthropic" {
  name        = "anthropic/api-key"
  description = "Anthropic API Key for Claude 3.5 Sonnet"

  tags = {
    Name = "anthropic-api-key"
    NFR  = "NFR-4 Security"
  }
}
```

**ECS Task Definition (Secrets 주입)**:

```yaml
# terraform/ecs_task_definition.tf

resource "aws_ecs_task_definition" "backend" {
  family                   = "backend"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = "1024"
  memory                   = "2048"

  # NFR-4: Task Execution Role (Secrets Manager 접근)
  execution_role_arn = aws_iam_role.ecs_execution.arn
  task_role_arn      = aws_iam_role.ecs_task.arn

  container_definitions = jsonencode([{
    name  = "backend"
    image = "${aws_ecr_repository.backend.repository_url}:latest"

    # NFR-4: Secrets Manager → 환경 변수 주입
    secrets = [
      {
        name      = "OPENAI_API_KEY"
        valueFrom = aws_secretsmanager_secret.openai.arn
      },
      {
        name      = "ANTHROPIC_API_KEY"
        valueFrom = aws_secretsmanager_secret.anthropic.arn
      },
      {
        name      = "TOSS_CLIENT_CERT"
        valueFrom = "${aws_secretsmanager_secret.toss_client_cert.arn}:client_cert::"
      },
      {
        name      = "TOSS_CLIENT_KEY"
        valueFrom = "${aws_secretsmanager_secret.toss_client_cert.arn}:client_key::"
      },
      {
        name      = "TOSS_CA_CERT"
        valueFrom = "${aws_secretsmanager_secret.toss_client_cert.arn}:ca_cert::"
      },
    ]

    # ... (나머지 설정)
  }])
}

# ECS Execution Role (Secrets Manager 읽기)
resource "aws_iam_role" "ecs_execution" {
  name = "ecs-execution-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ecs-tasks.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ecs_execution_secrets" {
  role       = aws_iam_role.ecs_execution.name
  policy_arn = "arn:aws:iam::aws:policy/SecretsManagerReadWrite"
}
```

#### 4.3 WAF (Web Application Firewall)

```yaml
# terraform/waf.tf

"""
NFR-4: WAF 구성

Acceptance Criteria:
- SQL Injection 방어
- XSS 방어
- Rate Limiting (DDoS 방어)
"""

# WAF ACL
resource "aws_wafv2_web_acl" "main" {
  name  = "community-feed-waf"
  scope = "CLOUDFRONT"  # CloudFront에 연결

  default_action {
    allow {}
  }

  # Rule 1: AWS Managed Rules (Core Rule Set)
  rule {
    name     = "AWSManagedRulesCommonRuleSet"
    priority = 1

    override_action {
      none {}
    }

    statement {
      managed_rule_group_statement {
        vendor_name = "AWS"
        name        = "AWSManagedRulesCommonRuleSet"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "AWSManagedRulesCommonRuleSetMetric"
      sampled_requests_enabled   = true
    }
  }

  # Rule 2: SQL Injection 방어
  rule {
    name     = "AWSManagedRulesSQLiRuleSet"
    priority = 2

    override_action {
      none {}
    }

    statement {
      managed_rule_group_statement {
        vendor_name = "AWS"
        name        = "AWSManagedRulesSQLiRuleSet"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "AWSManagedRulesSQLiRuleSetMetric"
      sampled_requests_enabled   = true
    }
  }

  # Rule 3: Rate Limiting (NFR-4: DDoS 방어)
  rule {
    name     = "RateLimitRule"
    priority = 3

    action {
      block {}
    }

    statement {
      rate_based_statement {
        limit              = 2000  # IP당 2000 req/5분
        aggregate_key_type = "IP"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "RateLimitRuleMetric"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "CommunityFeedWAFMetric"
    sampled_requests_enabled   = true
  }

  tags = {
    Name = "community-feed-waf"
    NFR  = "NFR-4 Security"
  }
}

# CloudFront에 WAF 연결
resource "aws_cloudfront_distribution" "main" {
  # ... (이전 설정)

  web_acl_id = aws_wafv2_web_acl.main.arn
}
```

---

### NFR-5: Monitoring & Observability

**목표**:
- 실시간 메트릭 모니터링
- 로그 중앙 집중화
- 장애 알림 (5분 이내)

#### 5.1 CloudWatch Dashboards

```python
# terraform/cloudwatch_dashboard.tf

"""
NFR-5: CloudWatch 대시보드

Acceptance Criteria:
- 핵심 메트릭 실시간 모니터링
- API 응답 시간, 에러율, 트래픽
- AI API 비용 추적
"""

resource "aws_cloudwatch_dashboard" "main" {
  dashboard_name = "community-feed-dashboard"

  dashboard_body = jsonencode({
    widgets = [
      # API 응답 시간 (NFR-1: p95 < 500ms)
      {
        type = "metric"
        properties = {
          metrics = [
            ["AWS/ApplicationELB", "TargetResponseTime", {
              stat = "p95"
              label = "API p95 Latency"
            }]
          ]
          period = 300
          stat   = "Average"
          region = "ap-northeast-2"
          title  = "API Response Time (p95)"
          yAxis = {
            left = {
              min = 0
              max = 1000  # 1초
            }
          }
          annotations = {
            horizontal = [{
              value = 500  # NFR-1 기준: 500ms
              label = "NFR-1 Threshold"
              fill  = "above"
            }]
          }
        }
      },

      # ECS CPU 사용률 (NFR-2: Auto Scaling)
      {
        type = "metric"
        properties = {
          metrics = [
            ["AWS/ECS", "CPUUtilization", {
              stat = "Average"
              label = "Backend CPU"
            }]
          ]
          period = 60
          region = "ap-northeast-2"
          title  = "ECS CPU Utilization"
          yAxis = {
            left = {
              min = 0
              max = 100
            }
          }
          annotations = {
            horizontal = [{
              value = 70  # NFR-2 기준: 70%
              label = "Auto Scaling Threshold"
              fill  = "above"
            }]
          }
        }
      },

      # RDS 연결 수 (NFR-2: Scalability)
      {
        type = "metric"
        properties = {
          metrics = [
            ["AWS/RDS", "DatabaseConnections", {
              stat = "Sum"
              label = "DB Connections"
            }]
          ]
          period = 60
          region = "ap-northeast-2"
          title  = "RDS Connection Count"
          yAxis = {
            left = {
              min = 0
              max = 200  # db.r6g.large 최대 연결 수
            }
          }
        }
      },

      # API 에러율 (NFR-3: Reliability)
      {
        type = "metric"
        properties = {
          metrics = [
            ["AWS/ApplicationELB", "HTTPCode_Target_5XX_Count", {
              stat = "Sum"
              label = "5xx Errors"
            }],
            [".", "RequestCount", {
              stat = "Sum"
              label = "Total Requests"
            }]
          ]
          period = 300
          region = "ap-northeast-2"
          title  = "API Error Rate"
        }
      },

      # AI API 비용 추적 (비용 최적화)
      {
        type = "metric"
        properties = {
          metrics = [
            ["CommunityFeed", "OpenAI_TokensUsed", {
              stat = "Sum"
              label = "OpenAI Tokens"
            }],
            [".", "Anthropic_TokensUsed", {
              stat = "Sum"
              label = "Anthropic Tokens"
            }]
          ]
          period = 3600  # 1시간
          region = "ap-northeast-2"
          title  = "AI API Token Usage"
        }
      },
    ]
  })
}
```

#### 5.2 CloudWatch Alarms

```yaml
# terraform/cloudwatch_alarms.tf

"""
NFR-5: CloudWatch 알람

Acceptance Criteria:
- 장애 알림 < 5분
- SNS 알림 (Slack, Email)
- 자동 복구 트리거
"""

# SNS Topic (알림)
resource "aws_sns_topic" "alerts" {
  name = "community-feed-alerts"

  tags = {
    Name = "alerts-topic"
    NFR  = "NFR-5 Monitoring"
  }
}

# Slack 알림 (Lambda)
resource "aws_sns_topic_subscription" "slack" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "lambda"
  endpoint  = aws_lambda_function.slack_notifier.arn
}

# Email 알림
resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = "devops@example.com"
}

# Alarm 1: API p95 Latency > 500ms (NFR-1)
resource "aws_cloudwatch_metric_alarm" "api_latency" {
  alarm_name          = "api-latency-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2  # 2번 연속
  metric_name         = "TargetResponseTime"
  namespace           = "AWS/ApplicationELB"
  period              = 300  # 5분
  statistic           = "p95"
  threshold           = 500  # 500ms
  alarm_description   = "NFR-1: API p95 latency > 500ms"
  alarm_actions       = [aws_sns_topic.alerts.arn]

  dimensions = {
    LoadBalancer = aws_lb.main.arn_suffix
  }
}

# Alarm 2: ECS CPU > 80% (NFR-2)
resource "aws_cloudwatch_metric_alarm" "ecs_cpu_high" {
  alarm_name          = "ecs-cpu-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/ECS"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  alarm_description   = "NFR-2: ECS CPU > 80%"
  alarm_actions       = [aws_sns_topic.alerts.arn]

  dimensions = {
    ServiceName = aws_ecs_service.backend.name
    ClusterName = aws_ecs_cluster.main.name
  }
}

# Alarm 3: API Error Rate > 5% (NFR-3)
resource "aws_cloudwatch_metric_alarm" "api_errors" {
  alarm_name          = "api-error-rate-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  threshold           = 5  # 5%
  alarm_description   = "NFR-3: API error rate > 5%"
  alarm_actions       = [aws_sns_topic.alerts.arn]

  metric_query {
    id          = "error_rate"
    expression  = "errors / requests * 100"
    label       = "Error Rate (%)"
    return_data = true
  }

  metric_query {
    id = "errors"
    metric {
      metric_name = "HTTPCode_Target_5XX_Count"
      namespace   = "AWS/ApplicationELB"
      period      = 300
      stat        = "Sum"
      dimensions = {
        LoadBalancer = aws_lb.main.arn_suffix
      }
    }
  }

  metric_query {
    id = "requests"
    metric {
      metric_name = "RequestCount"
      namespace   = "AWS/ApplicationELB"
      period      = 300
      stat        = "Sum"
      dimensions = {
        LoadBalancer = aws_lb.main.arn_suffix
      }
    }
  }
}

# Alarm 4: RDS 연결 수 > 180 (90%)
resource "aws_cloudwatch_metric_alarm" "rds_connections" {
  alarm_name          = "rds-connections-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "DatabaseConnections"
  namespace           = "AWS/RDS"
  period              = 300
  statistic           = "Sum"
  threshold           = 180  # 200개 중 90%
  alarm_description   = "NFR-2: RDS connections > 90%"
  alarm_actions       = [aws_sns_topic.alerts.arn]

  dimensions = {
    DBInstanceIdentifier = aws_db_instance.primary.id
  }
}
```

#### 5.3 Distributed Tracing (X-Ray)

```python
# backend/app/infrastructure/tracing.py

"""
NFR-5: AWS X-Ray 분산 추적

Acceptance Criteria:
- API 요청 전체 추적
- 병목 구간 식별
- AI API 호출 시간 추적
"""

from aws_xray_sdk.core import xray_recorder
from aws_xray_sdk.ext.fastapi.middleware import XRayMiddleware
from fastapi import FastAPI

app = FastAPI()

# NFR-5: X-Ray 미들웨어 추가
app.add_middleware(XRayMiddleware, recorder=xray_recorder)


@app.get("/api/posts")
@xray_recorder.capture("get_posts")
async def get_posts():
    """
    US-1.1: 피드 목록 (NFR-5: X-Ray 추적)
    """
    # Subsegment: DB 쿼리
    with xray_recorder.capture("query_database"):
        posts = await fetch_posts_from_db()

    # Subsegment: Redis 캐시
    with xray_recorder.capture("check_cache"):
        cached = await redis.get("feed:posts")

    return posts


@app.post("/api/translate")
@xray_recorder.capture("translate_post")
async def translate_post(text: str):
    """
    FR-1: AI 번역 (NFR-5: AI API 시간 추적)
    """
    # Subsegment: OpenAI API
    with xray_recorder.capture("openai_api_call") as subsegment:
        subsegment.put_metadata("model", "gpt-4-turbo")
        subsegment.put_metadata("tokens", len(text.split()))

        translated = await openai_client.translate(text)

    return {"translated": translated}
```

---

### 비용 최적화

#### AI API 비용 관리

```python
# backend/app/infrastructure/cost_optimization.py

"""
비용 최적화: AI API 사용량 제어

목표:
- OpenAI API 비용 < $500/월
- Anthropic API 비용 < $300/월
- 총 AI 비용 < $800/월
"""

import asyncio
from datetime import datetime, timedelta
from app.infrastructure.cache import CacheStrategy


class AIBudgetManager:
    """
    AI API 비용 제한
    """

    # 월별 예산 (USD)
    MONTHLY_BUDGET = {
        "openai": 500,     # GPT-4 Turbo (번역)
        "anthropic": 300,  # Claude 3.5 Sonnet (요약)
    }

    # 토큰당 비용 (USD)
    TOKEN_COST = {
        "openai": {
            "input": 0.01 / 1000,   # $0.01 / 1K tokens
            "output": 0.03 / 1000,  # $0.03 / 1K tokens
        },
        "anthropic": {
            "input": 0.003 / 1000,  # $0.003 / 1K tokens
            "output": 0.015 / 1000, # $0.015 / 1K tokens
        },
    }

    def __init__(self):
        self.cache = CacheStrategy()

    async def check_budget(self, provider: str, tokens: int) -> bool:
        """
        예산 초과 여부 확인

        Returns:
            True: 예산 내 (처리 가능)
            False: 예산 초과 (처리 불가)
        """
        # 이번 달 사용량 조회 (Redis)
        month_key = f"ai_budget:{provider}:{datetime.now().strftime('%Y-%m')}"
        used_tokens = await self.cache.redis.get(month_key) or 0
        used_tokens = int(used_tokens)

        # 예상 비용 계산
        estimated_cost = (
            tokens * self.TOKEN_COST[provider]["input"]
            + tokens * self.TOKEN_COST[provider]["output"]
        )

        # 월별 예산 확인
        budget_remaining = self.MONTHLY_BUDGET[provider] - (
            used_tokens * self.TOKEN_COST[provider]["input"]
        )

        if estimated_cost > budget_remaining:
            # 예산 초과 → 캐시로 대체
            return False

        # 사용량 기록
        await self.cache.redis.incrby(month_key, tokens)
        await self.cache.redis.expire(month_key, 2592000)  # 30일

        return True

    async def get_monthly_cost(self) -> dict:
        """
        이번 달 AI API 비용 조회
        """
        month_key_prefix = f"ai_budget:*:{datetime.now().strftime('%Y-%m')}"

        costs = {}
        async for key in self.cache.redis.scan_iter(match=month_key_prefix):
            provider = key.split(":")[1]
            tokens = int(await self.cache.redis.get(key) or 0)

            costs[provider] = {
                "tokens_used": tokens,
                "cost_usd": tokens * self.TOKEN_COST[provider]["input"],
                "budget_usd": self.MONTHLY_BUDGET[provider],
                "budget_remaining": self.MONTHLY_BUDGET[provider] - (
                    tokens * self.TOKEN_COST[provider]["input"]
                ),
            }

        return costs


# 사용 예시
budget_manager = AIBudgetManager()

async def translate_with_budget_check(text: str):
    """
    FR-1: AI 번역 (비용 제한)
    """
    tokens = len(text.split()) * 1.3  # 대략적인 토큰 수

    # 예산 확인
    if not await budget_manager.check_budget("openai", int(tokens)):
        # 예산 초과 → 캐시된 번역 사용 또는 원문 반환
        logger.warning(f"OpenAI budget exceeded, returning cached or original text")
        return text

    # 예산 내 → API 호출
    return await openai_client.translate(text)
```

#### RDS 비용 최적화

```yaml
# terraform/rds_cost_optimization.tf

"""
비용 최적화: RDS Reserved Instance

예상 비용 절감:
- On-Demand: $0.348/시간 × 730시간 = $254/월
- Reserved (1년): $0.232/시간 × 730시간 = $169/월
- 절감: $85/월 (33%)
"""

# Staging: 소규모 인스턴스 (db.t3.medium)
resource "aws_db_instance" "staging" {
  count = var.environment == "staging" ? 1 : 0

  identifier     = "community-feed-db-staging"
  instance_class = "db.t3.medium"  # $0.068/시간 → $50/월

  # Multi-AZ 비활성화 (Staging은 단일 AZ)
  multi_az = false

  # 백업 최소화
  backup_retention_period = 1

  # 스냅샷 생략
  skip_final_snapshot = true
}

# Production: Reserved Instance (1년 약정)
# 콘솔에서 수동 구매 필요
# db.r6g.large Reserved Instance (1년, 선결제 없음)
```

---

### 배포 전략

#### Blue/Green Deployment

```python
# scripts/blue_green_deploy.py

"""
Blue/Green 배포 스크립트

목표:
- 무중단 배포
- 롤백 가능 (5분 이내)
- 헬스체크 자동화
"""

import boto3
import time


def blue_green_deploy(cluster_name: str, service_name: str, new_task_def: str):
    """
    Blue/Green 배포 실행

    1. Green 환경 생성 (새 Task Definition)
    2. 헬스체크 통과 확인
    3. 트래픽 전환 (ALB Target Group)
    4. Blue 환경 종료
    """
    ecs = boto3.client("ecs")
    elbv2 = boto3.client("elbv2")

    # Step 1: Green 환경 생성
    print("Step 1: Creating Green environment...")
    ecs.update_service(
        cluster=cluster_name,
        service=service_name,
        taskDefinition=new_task_def,
        desiredCount=2,  # 최소 2개 태스크
    )

    # Step 2: 헬스체크 대기 (최대 5분)
    print("Step 2: Waiting for health checks...")
    for i in range(30):  # 30번 × 10초 = 5분
        response = ecs.describe_services(
            cluster=cluster_name,
            services=[service_name],
        )

        running_count = response["services"][0]["runningCount"]
        desired_count = response["services"][0]["desiredCount"]

        if running_count == desired_count:
            print(f"  ✓ All {desired_count} tasks are healthy")
            break

        print(f"  ⏳ Waiting... ({running_count}/{desired_count} healthy)")
        time.sleep(10)
    else:
        raise Exception("Health check timeout (5 minutes)")

    # Step 3: 트래픽 전환 (이미 ALB가 자동으로 처리)
    print("Step 3: Traffic switched to Green environment")

    # Step 4: Blue 환경 종료 (이전 Task Definition 자동 종료)
    print("Step 4: Blue environment terminated")
    print("✅ Deployment complete!")


# 실행
if __name__ == "__main__":
    blue_green_deploy(
        cluster_name="community-feed-cluster",
        service_name="backend-service",
        new_task_def="backend:123",
    )
```

---

### 다음 단계

1. **Terraform 실행**: `terraform init && terraform apply`
2. **CI/CD 설정**: GitHub Secrets 추가 (AWS 자격 증명)
3. **모니터링 설정**: CloudWatch 알람 + Slack 알림 연동
4. **비용 추적**: AWS Cost Explorer 대시보드 생성
5. **재해 복구 테스트**: RDS 스냅샷 복구 훈련 (분기별)

---

이상으로 5개의 핵심 개발 기획서를 완성했습니다!
