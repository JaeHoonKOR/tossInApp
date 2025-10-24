# Backend 개발 기획서 - FastAPI 구조 및 최적화

> **작성일**: 2025-10-23
> **대상**: Backend 개발자
> **기술 스택**: FastAPI, Python 3.11, PostgreSQL 15, Redis 7, Celery, RabbitMQ
> **목표**: 고성능 비동기 처리 + AI 파이프라인 통합 + 디버깅 친화적 구조

---

## 📋 목차

1. [프로젝트 구조](#프로젝트-구조)
2. [FastAPI 아키텍처](#fastapi-아키텍처)
3. [데이터베이스 설계](#데이터베이스-설계)
4. [타입 시스템 (Pydantic)](#타입-시스템-pydantic)
5. [API 엔드포인트 설계](#api-엔드포인트-설계)
6. [비동기 작업 (Celery)](#비동기-작업-celery)
7. [외부 API 통합](#외부-api-통합)
8. [AI 파이프라인](#ai-파이프라인)
9. [인증 및 보안](#인증-및-보안)
10. [성능 최적화](#성능-최적화)
11. [로깅 및 모니터링](#로깅-및-모니터링)
12. [환경 설정](#환경-설정)

---

## 프로젝트 구조

### 최종 디렉토리 구조
```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI 앱 진입점
│   ├── config.py                # 설정 관리
│   ├── dependencies.py          # 의존성 주입
│   │
│   ├── api/                     # API 라우터
│   │   ├── __init__.py
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── feed.py          # 피드 API
│   │   │   ├── portfolio.py     # 포트폴리오 API
│   │   │   ├── sentiment.py     # 감정 분석 API
│   │   │   ├── search.py        # 검색 API
│   │   │   └── health.py        # Health Check
│   │
│   ├── core/                    # 핵심 로직
│   │   ├── __init__.py
│   │   ├── security.py          # 인증/보안
│   │   ├── mtls.py              # mTLS 클라이언트
│   │   ├── cache.py             # Redis 캐싱
│   │   └── logging.py           # 로깅 설정
│   │
│   ├── models/                  # SQLAlchemy 모델
│   │   ├── __init__.py
│   │   ├── base.py              # Base 모델
│   │   ├── post.py              # 게시물 모델
│   │   ├── stock.py             # 종목 모델
│   │   ├── user.py              # 유저 모델
│   │   └── sentiment.py         # 감정 분석 모델
│   │
│   ├── schemas/                 # Pydantic 스키마
│   │   ├── __init__.py
│   │   ├── feed.py              # 피드 스키마
│   │   ├── portfolio.py         # 포트폴리오 스키마
│   │   ├── sentiment.py         # 감정 스키마
│   │   └── common.py            # 공통 스키마
│   │
│   ├── services/                # 비즈니스 로직
│   │   ├── __init__.py
│   │   ├── feed_service.py      # 피드 서비스
│   │   ├── portfolio_service.py # 포트폴리오 서비스
│   │   ├── sentiment_service.py # 감정 분석 서비스
│   │   ├── translation_service.py # 번역 서비스
│   │   └── collector_service.py # 데이터 수집 서비스
│   │
│   ├── repositories/            # 데이터 접근 계층
│   │   ├── __init__.py
│   │   ├── base.py              # Base Repository
│   │   ├── post_repository.py
│   │   ├── stock_repository.py
│   │   └── user_repository.py
│   │
│   ├── external/                # 외부 API 클라이언트
│   │   ├── __init__.py
│   │   ├── reddit_client.py     # Reddit API
│   │   ├── twitter_client.py    # Twitter/X API
│   │   ├── stocktwits_client.py # Stocktwits API
│   │   └── toss_client.py       # 토스증권 API
│   │
│   ├── ai/                      # AI/ML 파이프라인
│   │   ├── __init__.py
│   │   ├── translator.py        # GPT-4 번역
│   │   ├── summarizer.py        # Claude 3.5 요약
│   │   ├── sentiment_analyzer.py # FinBERT 감정분석
│   │   └── models.py            # AI 모델 래퍼
│   │
│   ├── tasks/                   # Celery 태스크
│   │   ├── __init__.py
│   │   ├── collector.py         # 데이터 수집 작업
│   │   ├── translator.py        # 번역 작업
│   │   ├── analyzer.py          # 분석 작업
│   │   └── scheduler.py         # 스케줄러
│   │
│   ├── db/                      # 데이터베이스 관련
│   │   ├── __init__.py
│   │   ├── session.py           # DB 세션
│   │   ├── migrations/          # Alembic 마이그레이션
│   │   └── init_db.py           # DB 초기화
│   │
│   └── utils/                   # 유틸리티
│       ├── __init__.py
│       ├── date.py              # 날짜 처리
│       ├── text.py              # 텍스트 처리
│       └── validators.py        # 유효성 검증
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # Pytest 설정
│   ├── test_api/
│   ├── test_services/
│   └── test_ai/
│
├── scripts/
│   ├── init_db.py               # DB 초기화 스크립트
│   ├── seed_data.py             # 테스트 데이터
│   └── run_collector.py         # 수집기 실행
│
├── .env                         # 환경변수
├── .env.example                 # 환경변수 예시
├── requirements.txt             # 패키지 의존성
├── requirements-dev.txt         # 개발 의존성
├── alembic.ini                  # Alembic 설정
├── pytest.ini                   # Pytest 설정
└── Dockerfile                   # Docker 이미지
```

---

## FastAPI 아키텍처

### 1. 메인 애플리케이션 (main.py)

```python
# app/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware

from app.config import settings
from app.core.logging import setup_logging
from app.core.cache import init_redis
from app.db.session import engine
from app.api.v1 import feed, portfolio, sentiment, search, health

# 로깅 설정
setup_logging()

@asynccontextmanager
async def lifespan(app: FastAPI):
    """
    애플리케이션 생명주기 관리
    """
    # 시작 시
    logger.info("Starting application...")
    await init_redis()

    # DB 연결 테스트
    async with engine.begin() as conn:
        await conn.execute("SELECT 1")

    logger.info("Application started successfully")

    yield

    # 종료 시
    logger.info("Shutting down application...")
    await redis.close()
    logger.info("Application shut down")

# FastAPI 앱 생성
app = FastAPI(
    title="글로벌 주식 커뮤니티 피드 API",
    description="Reddit, Twitter, Stocktwits 한글 번역 피드",
    version="1.0.0",
    docs_url="/api/docs" if settings.ENV != "production" else None,
    redoc_url="/api/redoc" if settings.ENV != "production" else None,
    lifespan=lifespan,
)

# 미들웨어
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.add_middleware(GZipMiddleware, minimum_size=1000)

# 라우터 등록
app.include_router(
    health.router,
    prefix="/api/health",
    tags=["Health"],
)

app.include_router(
    feed.router,
    prefix="/api/v1/feed",
    tags=["Feed"],
)

app.include_router(
    portfolio.router,
    prefix="/api/v1/portfolio",
    tags=["Portfolio"],
)

app.include_router(
    sentiment.router,
    prefix="/api/v1/sentiment",
    tags=["Sentiment"],
)

app.include_router(
    search.router,
    prefix="/api/v1/search",
    tags=["Search"],
)

# 전역 예외 핸들러
@app.exception_handler(Exception)
async def global_exception_handler(request, exc):
    logger.error(f"Global exception: {exc}", exc_info=True)
    return JSONResponse(
        status_code=500,
        content={
            "success": False,
            "error": {
                "code": "INTERNAL_ERROR",
                "message": "서버 오류가 발생했어요",
            },
        },
    )
```

### 2. 설정 관리 (config.py)

```python
# app/config.py
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    """
    환경변수 기반 설정
    """
    # 애플리케이션
    APP_NAME: str = "Community Feed API"
    ENV: str = "development"  # development | staging | production
    DEBUG: bool = False
    API_V1_PREFIX: str = "/api/v1"

    # 서버
    HOST: str = "0.0.0.0"
    PORT: int = 8000
    WORKERS: int = 4

    # CORS
    CORS_ORIGINS: list[str] = [
        "http://localhost:3000",
        "http://localhost:3001",
    ]

    # 데이터베이스
    DATABASE_URL: str = "postgresql+asyncpg://user:pass@localhost:5432/community_feed"
    DB_POOL_SIZE: int = 20
    DB_MAX_OVERFLOW: int = 10

    # Redis
    REDIS_URL: str = "redis://localhost:6379/0"
    REDIS_CACHE_TTL: int = 3600  # 1시간

    # Celery
    CELERY_BROKER_URL: str = "amqp://guest:guest@localhost:5672//"
    CELERY_RESULT_BACKEND: str = "redis://localhost:6379/1"

    # 외부 API - Reddit
    REDDIT_CLIENT_ID: str
    REDDIT_CLIENT_SECRET: str
    REDDIT_USER_AGENT: str = "GlobalStockFeed/1.0"

    # 외부 API - Twitter/X
    TWITTER_API_KEY: str
    TWITTER_API_SECRET: str
    TWITTER_BEARER_TOKEN: str

    # 외부 API - Stocktwits
    STOCKTWITS_API_TOKEN: str

    # 외부 API - 토스증권
    TOSS_API_BASE_URL: str = "https://api.toss.im"
    TOSS_APP_ID: str
    TOSS_MTLS_CERT_PATH: str = "/certs/client.crt"
    TOSS_MTLS_KEY_PATH: str = "/certs/client.key"

    # AI - OpenAI
    OPENAI_API_KEY: str
    OPENAI_MODEL: str = "gpt-4-turbo"
    OPENAI_MAX_TOKENS: int = 1000

    # AI - Anthropic
    ANTHROPIC_API_KEY: str
    ANTHROPIC_MODEL: str = "claude-3-5-sonnet-20240229"

    # AI - FinBERT
    FINBERT_MODEL: str = "ProsusAI/finbert"

    # 로깅
    LOG_LEVEL: str = "INFO"
    LOG_FORMAT: str = "json"  # json | text

    # Sentry
    SENTRY_DSN: str | None = None

    # 속도 제한
    RATE_LIMIT_PER_MINUTE: int = 60

    # 페이지네이션
    DEFAULT_PAGE_SIZE: int = 20
    MAX_PAGE_SIZE: int = 100

    class Config:
        env_file = ".env"
        case_sensitive = True

@lru_cache()
def get_settings() -> Settings:
    """
    설정 싱글톤 (캐싱)
    """
    return Settings()

settings = get_settings()
```

### 3. 의존성 주입 (dependencies.py)

```python
# app/dependencies.py
from typing import AsyncGenerator
from fastapi import Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.session import async_session
from app.core.security import verify_token
from app.core.cache import get_redis

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """
    DB 세션 의존성
    """
    async with async_session() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()

async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db),
):
    """
    현재 유저 인증
    """
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="인증이 필요해요",
        headers={"WWW-Authenticate": "Bearer"},
    )

    payload = verify_token(token)
    if payload is None:
        raise credentials_exception

    user_id: str = payload.get("sub")
    if user_id is None:
        raise credentials_exception

    # DB에서 유저 조회
    user = await UserRepository(db).get_by_id(user_id)
    if user is None:
        raise credentials_exception

    return user

async def get_redis_client():
    """
    Redis 클라이언트 의존성
    """
    return await get_redis()
```

---

## 데이터베이스 설계

### 1. ERD (Entity Relationship Diagram)

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│    User     │         │     Post     │         │    Stock    │
├─────────────┤         ├──────────────┤         ├─────────────┤
│ id          │         │ id           │         │ symbol      │
│ toss_user_id│◄───┐    │ stock_symbol │────────►│ name        │
│ created_at  │    │    │ platform     │         │ name_ko     │
└─────────────┘    │    │ title        │         │ exchange    │
                   │    │ title_ko     │         │ sector      │
┌─────────────┐    │    │ content      │         │ logo_url    │
│  Portfolio  │    │    │ content_ko   │         └─────────────┘
├─────────────┤    │    │ summary      │
│ user_id     │────┘    │ author       │         ┌─────────────┐
│ stock_symbol│         │ published_at │         │  Sentiment  │
│ quantity    │         │ upvotes      │         ├─────────────┤
│ avg_price   │         │ sentiment_id │────────►│ id          │
└─────────────┘         │ importance   │         │ type        │
                        │ created_at   │         │ score       │
                        └──────────────┘         │ confidence  │
                                                 └─────────────┘
```

### 2. SQLAlchemy 모델

```python
# app/models/base.py
from datetime import datetime
from sqlalchemy import Column, DateTime
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class TimestampMixin:
    """
    생성/수정 시간 자동 추가
    """
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False)
    updated_at = Column(
        DateTime,
        default=datetime.utcnow,
        onupdate=datetime.utcnow,
        nullable=False,
    )
```

```python
# app/models/post.py
from sqlalchemy import Column, String, Integer, Text, Enum, ForeignKey, Index
from sqlalchemy.orm import relationship
from sqlalchemy.dialects.postgresql import UUID
import uuid

from app.models.base import Base, TimestampMixin

class Post(Base, TimestampMixin):
    """
    게시물 모델
    """
    __tablename__ = "posts"

    # 기본 필드
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    stock_symbol = Column(String(10), ForeignKey("stocks.symbol"), nullable=False, index=True)
    platform = Column(
        Enum("reddit", "twitter", "stocktwits", name="platform_enum"),
        nullable=False,
        index=True,
    )
    original_url = Column(String(500), unique=True, nullable=False)

    # 콘텐츠
    title = Column(String(500), nullable=False)
    title_ko = Column(String(500))
    content = Column(Text)
    content_ko = Column(Text)
    summary = Column(Text)

    # 메타데이터
    author = Column(String(100), nullable=False)
    author_avatar = Column(String(500))
    published_at = Column(DateTime, nullable=False, index=True)

    # 상호작용 지표
    upvotes = Column(Integer, default=0)
    downvotes = Column(Integer, default=0)
    comments = Column(Integer, default=0)
    shares = Column(Integer, default=0)

    # AI 분석
    sentiment_id = Column(UUID(as_uuid=True), ForeignKey("sentiments.id"))
    keywords = Column(ARRAY(String))  # PostgreSQL Array
    importance = Column(Integer, default=0)  # 0-100

    # 이미지
    thumbnail = Column(String(500))
    blur_hash = Column(String(100))

    # 관계
    stock = relationship("Stock", back_populates="posts")
    sentiment = relationship("Sentiment", back_populates="post")

    # 인덱스
    __table_args__ = (
        Index("idx_stock_published", "stock_symbol", "published_at"),
        Index("idx_platform_published", "platform", "published_at"),
    )
```

```python
# app/models/stock.py
from sqlalchemy import Column, String
from sqlalchemy.orm import relationship

from app.models.base import Base, TimestampMixin

class Stock(Base, TimestampMixin):
    """
    종목 모델
    """
    __tablename__ = "stocks"

    symbol = Column(String(10), primary_key=True)  # "NVDA"
    name = Column(String(200), nullable=False)     # "NVIDIA Corporation"
    name_ko = Column(String(200))                  # "엔비디아"
    exchange = Column(String(20))                  # "NASDAQ"
    sector = Column(String(100))                   # "Technology"
    industry = Column(String(100))                 # "Semiconductors"
    logo_url = Column(String(500))
    market_cap = Column(BigInteger)

    # 관계
    posts = relationship("Post", back_populates="stock")
    portfolios = relationship("Portfolio", back_populates="stock")
```

```python
# app/models/sentiment.py
from sqlalchemy import Column, Float, Enum, Text
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import relationship
import uuid

from app.models.base import Base, TimestampMixin

class Sentiment(Base, TimestampMixin):
    """
    감정 분석 모델
    """
    __tablename__ = "sentiments"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    type = Column(
        Enum("bullish", "bearish", "neutral", name="sentiment_enum"),
        nullable=False,
    )
    score = Column(Float, nullable=False)        # 0-100
    confidence = Column(Float, nullable=False)   # 0-1
    reasoning = Column(Text)                     # AI 판단 근거

    # 관계
    post = relationship("Post", back_populates="sentiment", uselist=False)
```

```python
# app/models/user.py
from sqlalchemy import Column, String
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import relationship
import uuid

from app.models.base import Base, TimestampMixin

class User(Base, TimestampMixin):
    """
    유저 모델 (토스 연동)
    """
    __tablename__ = "users"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    toss_user_id = Column(String(100), unique=True, nullable=False, index=True)

    # 관계
    portfolios = relationship("Portfolio", back_populates="user")

class Portfolio(Base, TimestampMixin):
    """
    포트폴리오 (유저 보유 종목)
    """
    __tablename__ = "portfolios"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=False)
    stock_symbol = Column(String(10), ForeignKey("stocks.symbol"), nullable=False)

    # 보유 정보
    quantity = Column(Integer, nullable=False)
    avg_price = Column(Float, nullable=False)   # USD

    # 관계
    user = relationship("User", back_populates="portfolios")
    stock = relationship("Stock", back_populates="portfolios")

    __table_args__ = (
        Index("idx_user_stock", "user_id", "stock_symbol", unique=True),
    )
```

### 3. Alembic 마이그레이션

```python
# alembic/versions/001_initial_schema.py
"""Initial schema

Revision ID: 001
Create Date: 2025-10-23
"""
from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql

def upgrade():
    # Stocks 테이블
    op.create_table(
        'stocks',
        sa.Column('symbol', sa.String(10), primary_key=True),
        sa.Column('name', sa.String(200), nullable=False),
        sa.Column('name_ko', sa.String(200)),
        sa.Column('exchange', sa.String(20)),
        sa.Column('sector', sa.String(100)),
        sa.Column('industry', sa.String(100)),
        sa.Column('logo_url', sa.String(500)),
        sa.Column('market_cap', sa.BigInteger()),
        sa.Column('created_at', sa.DateTime(), nullable=False),
        sa.Column('updated_at', sa.DateTime(), nullable=False),
    )

    # Sentiments 테이블
    op.create_table(
        'sentiments',
        sa.Column('id', postgresql.UUID(as_uuid=True), primary_key=True),
        sa.Column('type', sa.Enum('bullish', 'bearish', 'neutral', name='sentiment_enum'), nullable=False),
        sa.Column('score', sa.Float(), nullable=False),
        sa.Column('confidence', sa.Float(), nullable=False),
        sa.Column('reasoning', sa.Text()),
        sa.Column('created_at', sa.DateTime(), nullable=False),
        sa.Column('updated_at', sa.DateTime(), nullable=False),
    )

    # Posts 테이블
    op.create_table(
        'posts',
        sa.Column('id', postgresql.UUID(as_uuid=True), primary_key=True),
        sa.Column('stock_symbol', sa.String(10), sa.ForeignKey('stocks.symbol'), nullable=False),
        sa.Column('platform', sa.Enum('reddit', 'twitter', 'stocktwits', name='platform_enum'), nullable=False),
        sa.Column('original_url', sa.String(500), unique=True, nullable=False),
        sa.Column('title', sa.String(500), nullable=False),
        sa.Column('title_ko', sa.String(500)),
        sa.Column('content', sa.Text()),
        sa.Column('content_ko', sa.Text()),
        sa.Column('summary', sa.Text()),
        sa.Column('author', sa.String(100), nullable=False),
        sa.Column('author_avatar', sa.String(500)),
        sa.Column('published_at', sa.DateTime(), nullable=False),
        sa.Column('upvotes', sa.Integer(), default=0),
        sa.Column('downvotes', sa.Integer(), default=0),
        sa.Column('comments', sa.Integer(), default=0),
        sa.Column('shares', sa.Integer(), default=0),
        sa.Column('sentiment_id', postgresql.UUID(as_uuid=True), sa.ForeignKey('sentiments.id')),
        sa.Column('keywords', postgresql.ARRAY(sa.String())),
        sa.Column('importance', sa.Integer(), default=0),
        sa.Column('thumbnail', sa.String(500)),
        sa.Column('blur_hash', sa.String(100)),
        sa.Column('created_at', sa.DateTime(), nullable=False),
        sa.Column('updated_at', sa.DateTime(), nullable=False),
    )

    # 인덱스
    op.create_index('idx_posts_stock_symbol', 'posts', ['stock_symbol'])
    op.create_index('idx_posts_platform', 'posts', ['platform'])
    op.create_index('idx_posts_published_at', 'posts', ['published_at'])
    op.create_index('idx_posts_stock_published', 'posts', ['stock_symbol', 'published_at'])

def downgrade():
    op.drop_index('idx_posts_stock_published')
    op.drop_index('idx_posts_published_at')
    op.drop_index('idx_posts_platform')
    op.drop_index('idx_posts_stock_symbol')
    op.drop_table('posts')
    op.drop_table('sentiments')
    op.drop_table('stocks')
    op.execute('DROP TYPE sentiment_enum')
    op.execute('DROP TYPE platform_enum')
```

---

## 타입 시스템 (Pydantic)

### 1. 공통 스키마 (schemas/common.py)

```python
# app/schemas/common.py
from pydantic import BaseModel, Field
from typing import Generic, TypeVar
from datetime import datetime

T = TypeVar('T')

class PaginationParams(BaseModel):
    """
    페이지네이션 파라미터
    """
    page: int = Field(default=1, ge=1, description="페이지 번호")
    page_size: int = Field(default=20, ge=1, le=100, description="페이지 크기")

class PaginatedResponse(BaseModel, Generic[T]):
    """
    페이지네이션 응답
    """
    items: list[T]
    total: int = Field(description="전체 아이템 수")
    page: int
    page_size: int
    has_next: bool = Field(description="다음 페이지 존재 여부")

    @staticmethod
    def create(items: list[T], total: int, page: int, page_size: int) -> "PaginatedResponse[T]":
        return PaginatedResponse(
            items=items,
            total=total,
            page=page,
            page_size=page_size,
            has_next=(page * page_size) < total,
        )

class ApiResponse(BaseModel, Generic[T]):
    """
    API 응답 래퍼
    """
    success: bool
    data: T | None = None
    error: dict | None = None
    timestamp: datetime = Field(default_factory=datetime.utcnow)

class ErrorDetail(BaseModel):
    """
    에러 상세
    """
    code: str
    message: str
    details: dict | None = None
```

### 2. 피드 스키마 (schemas/feed.py)

```python
# app/schemas/feed.py
from pydantic import BaseModel, Field, HttpUrl
from datetime import datetime
from enum import Enum
from uuid import UUID

class PlatformEnum(str, Enum):
    """플랫폼 타입"""
    REDDIT = "reddit"
    TWITTER = "twitter"
    STOCKTWITS = "stocktwits"

class SortOrderEnum(str, Enum):
    """정렬 순서"""
    LATEST = "latest"
    POPULAR = "popular"
    TRENDING = "trending"

class SentimentTypeEnum(str, Enum):
    """감정 타입"""
    BULLISH = "bullish"
    BEARISH = "bearish"
    NEUTRAL = "neutral"

class SentimentSchema(BaseModel):
    """감정 분석 스키마"""
    type: SentimentTypeEnum
    score: float = Field(ge=0, le=100, description="감정 점수 (0-100)")
    confidence: float = Field(ge=0, le=1, description="신뢰도 (0-1)")
    reasoning: str | None = Field(default=None, description="AI 판단 근거")

class PostBase(BaseModel):
    """게시물 기본 스키마"""
    stock_symbol: str = Field(max_length=10)
    platform: PlatformEnum
    original_url: HttpUrl
    title: str
    title_ko: str | None = None
    content: str | None = None
    content_ko: str | None = None
    summary: str | None = None
    author: str
    author_avatar: HttpUrl | None = None
    published_at: datetime
    upvotes: int = 0
    downvotes: int = 0
    comments: int = 0
    shares: int = 0
    keywords: list[str] = []
    importance: int = Field(ge=0, le=100, default=0)
    thumbnail: HttpUrl | None = None
    blur_hash: str | None = None

class PostCreate(PostBase):
    """게시물 생성 스키마"""
    pass

class PostResponse(PostBase):
    """게시물 응답 스키마"""
    id: UUID
    sentiment: SentimentSchema | None = None
    created_at: datetime
    updated_at: datetime

    class Config:
        from_attributes = True  # SQLAlchemy 모델 → Pydantic

class FeedFilterParams(BaseModel):
    """피드 필터 파라미터"""
    stock_symbols: list[str] | None = Field(default=None, description="종목 필터")
    platforms: list[PlatformEnum] | None = Field(default=None, description="플랫폼 필터")
    sentiments: list[SentimentTypeEnum] | None = Field(default=None, description="감정 필터")
    min_importance: int | None = Field(default=None, ge=0, le=100, description="최소 중요도")
    sort_by: SortOrderEnum = Field(default=SortOrderEnum.LATEST, description="정렬")

class FeedStatsResponse(BaseModel):
    """피드 통계 응답"""
    total_posts: int
    sentiment_distribution: dict[SentimentTypeEnum, int]
    top_keywords: list[dict[str, str | int]]  # [{"keyword": "...", "count": ...}]
    platform_distribution: dict[PlatformEnum, int]
```

---

## API 엔드포인트 설계

### 1. 피드 API (api/v1/feed.py)

```python
# app/api/v1/feed.py
from fastapi import APIRouter, Depends, Query
from sqlalchemy.ext.asyncio import AsyncSession
from typing import Annotated

from app.dependencies import get_db
from app.schemas.feed import (
    PostResponse,
    FeedFilterParams,
    FeedStatsResponse,
)
from app.schemas.common import PaginatedResponse, PaginationParams
from app.services.feed_service import FeedService

router = APIRouter()

@router.get(
    "",
    response_model=PaginatedResponse[PostResponse],
    summary="피드 목록 조회",
    description="필터와 페이지네이션을 적용한 피드 목록 조회",
)
async def get_feed(
    db: Annotated[AsyncSession, Depends(get_db)],
    filter_params: Annotated[FeedFilterParams, Depends()],
    pagination: Annotated[PaginationParams, Depends()],
):
    """
    피드 목록 조회

    - **stock_symbols**: 종목 필터 (예: ["NVDA", "TSLA"])
    - **platforms**: 플랫폼 필터 (예: ["reddit", "twitter"])
    - **sentiments**: 감정 필터 (예: ["bullish"])
    - **min_importance**: 최소 중요도 (0-100)
    - **sort_by**: 정렬 (latest | popular | trending)
    - **page**: 페이지 번호 (기본값: 1)
    - **page_size**: 페이지 크기 (기본값: 20, 최대: 100)
    """
    service = FeedService(db)

    posts, total = await service.get_feed(
        filter_params=filter_params,
        page=pagination.page,
        page_size=pagination.page_size,
    )

    return PaginatedResponse.create(
        items=posts,
        total=total,
        page=pagination.page,
        page_size=pagination.page_size,
    )

@router.get(
    "/{post_id}",
    response_model=PostResponse,
    summary="게시물 상세 조회",
)
async def get_post_detail(
    post_id: UUID,
    db: Annotated[AsyncSession, Depends(get_db)],
):
    """게시물 상세 정보 조회"""
    service = FeedService(db)
    post = await service.get_post_by_id(post_id)

    if post is None:
        raise HTTPException(status_code=404, detail="게시물을 찾을 수 없어요")

    return post

@router.get(
    "/stats",
    response_model=FeedStatsResponse,
    summary="피드 통계",
)
async def get_feed_stats(
    stock_symbols: Annotated[list[str] | None, Query()] = None,
    db: Annotated[AsyncSession, Depends(get_db)],
):
    """피드 통계 조회 (감정 분포, 키워드, 플랫폼 분포)"""
    service = FeedService(db)
    stats = await service.get_stats(stock_symbols=stock_symbols)
    return stats

@router.post(
    "/{post_id}/bookmark",
    status_code=204,
    summary="북마크 토글",
)
async def toggle_bookmark(
    post_id: UUID,
    db: Annotated[AsyncSession, Depends(get_db)],
    current_user: Annotated[User, Depends(get_current_user)],
):
    """게시물 북마크 추가/제거"""
    service = FeedService(db)
    await service.toggle_bookmark(user_id=current_user.id, post_id=post_id)
```

### 2. 포트폴리오 API (api/v1/portfolio.py)

```python
# app/api/v1/portfolio.py
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession
from typing import Annotated

from app.dependencies import get_db, get_current_user
from app.schemas.portfolio import PortfolioResponse
from app.services.portfolio_service import PortfolioService
from app.models.user import User

router = APIRouter()

@router.get(
    "",
    response_model=PortfolioResponse,
    summary="포트폴리오 조회",
)
async def get_portfolio(
    db: Annotated[AsyncSession, Depends(get_db)],
    current_user: Annotated[User, Depends(get_current_user)],
):
    """
    토스증권 연동 포트폴리오 조회

    - 보유 종목 목록
    - 평균 단가, 현재가, 손익
    """
    service = PortfolioService(db)
    portfolio = await service.get_portfolio(user_id=current_user.id)
    return portfolio

@router.post(
    "/refresh",
    response_model=PortfolioResponse,
    summary="포트폴리오 새로고침",
)
async def refresh_portfolio(
    db: Annotated[AsyncSession, Depends(get_db)],
    current_user: Annotated[User, Depends(get_current_user)],
):
    """토스증권 API에서 최신 포트폴리오 가져오기"""
    service = PortfolioService(db)
    portfolio = await service.refresh_portfolio(user_id=current_user.id)
    return portfolio
```

### 3. 감정 분석 API (api/v1/sentiment.py)

```python
# app/api/v1/sentiment.py
from fastapi import APIRouter, Depends, Query
from sqlalchemy.ext.asyncio import AsyncSession
from typing import Annotated
from enum import Enum

from app.dependencies import get_db
from app.schemas.sentiment import SentimentStatsResponse
from app.services.sentiment_service import SentimentService

router = APIRouter()

class TimeRangeEnum(str, Enum):
    ONE_HOUR = "1h"
    ONE_DAY = "24h"
    ONE_WEEK = "7d"
    ONE_MONTH = "30d"

@router.get(
    "/stats/{stock_symbol}",
    response_model=SentimentStatsResponse,
    summary="종목별 감정 통계",
)
async def get_sentiment_stats(
    stock_symbol: str,
    time_range: TimeRangeEnum = Query(default=TimeRangeEnum.ONE_DAY),
    db: Annotated[AsyncSession, Depends(get_db)],
):
    """
    종목별 커뮤니티 감정 통계

    - **sentiment**: bullish/bearish/neutral 비율
    - **trend**: rising/falling/stable
    - **trend_change**: 이전 기간 대비 변화율
    - **volume_change**: 언급량 변화율
    """
    service = SentimentService(db)
    stats = await service.get_stats(
        stock_symbol=stock_symbol,
        time_range=time_range.value,
    )
    return stats
```

---

## 🎯 PRD 기반 요구사항

> **기반 문서**: `PRD_글로벌주식커뮤니티번역피드.md`
> **업데이트**: 2025-10-24
> **목적**: PRD의 Functional/Non-Functional Requirements를 Backend API 스펙으로 매핑

---

### 1. User Stories → API Endpoint 매핑

#### Epic 1: 정보 탐색 (Information Discovery)

| User Story | API Endpoint | 메서드 | 설명 | 우선순위 |
|-----------|-------------|--------|------|---------|
| **US-1.1**: AI 번역 게시물 읽기 | `GET /api/v1/feed` | GET | 번역된 피드 목록 조회 | P0 (MVP) |
| **US-1.2**: 3줄 요약 보기 | `GET /api/v1/feed/{post_id}` | GET | 게시물 상세 (요약 포함) | P0 (MVP) |
| **US-1.3**: 포트폴리오 필터링 | `GET /api/v1/portfolio` | GET | 토스 포트폴리오 조회 | P1 (Phase 1) |

```python
# API 스펙 예시: US-1.1 AI 번역 게시물 읽기
# app/api/v1/feed.py

@router.get(
    "",
    response_model=PaginatedResponse[PostResponse],
    summary="피드 목록 조회 (US-1.1)",
    description="""
    AI 번역된 게시물 피드 조회

    **User Story**: US-1.1 AI 번역된 게시물 읽기
    **Acceptance Criteria**:
    - Reddit r/wallstreetbets 게시물이 한글로 번역되어 표시
    - GPT-4 Turbo 번역 사용
    - 금융 용어 정확 번역
    - 평균 3초 이내 번역 완료

    **Response Fields**:
    - title_ko: GPT-4 번역 제목
    - content_ko: GPT-4 번역 본문
    - summary: Claude 3.5 요약 (150자 이내)
    - sentiment: FinBERT 감정 분석 결과
    - original_url: 원문 링크 (Fair Use 필수)
    """,
)
async def get_feed(
    db: Annotated[AsyncSession, Depends(get_db)],
    filter_params: Annotated[FeedFilterParams, Depends()],
    pagination: Annotated[PaginationParams, Depends()],
):
    service = FeedService(db)
    posts, total = await service.get_feed(
        filter_params=filter_params,
        page=pagination.page,
        page_size=pagination.page_size,
    )

    return PaginatedResponse.create(
        items=posts,
        total=total,
        page=pagination.page,
        page_size=pagination.page_size,
    )
```

#### Epic 2: 신뢰성 확보 (Trust & Confidence)

| User Story | API Endpoint | 메서드 | 설명 | 우선순위 |
|-----------|-------------|--------|------|---------|
| **US-2.1**: 감정 분석 보기 | `GET /api/v1/sentiment/stats/{symbol}` | GET | 종목별 감정 통계 | P1 (Phase 1) |
| **US-2.2**: 커뮤니티 검증 지표 | `GET /api/v1/feed` | GET | Upvote/댓글 수 포함 | P0 (MVP) |
| **US-2.3**: 원문 링크 클릭 | `GET /api/v1/feed` | GET | original_url 필드 제공 | P0 (MVP) |

```python
# API 스펙 예시: US-2.1 감정 분석 보기
# app/api/v1/sentiment.py

@router.get(
    "/stats/{stock_symbol}",
    response_model=SentimentStatsResponse,
    summary="종목별 감정 통계 (US-2.1)",
    description="""
    종목별 커뮤니티 감정 분석 통계

    **User Story**: US-2.1 감정 분석 보기
    **Acceptance Criteria**:
    - Bullish/Bearish/Neutral 감정 표시
    - FinBERT 모델 사용
    - 종목별 전체 감정 통계 제공 (예: "NVDA Bullish 75%")
    - 감정 분석 정확도 80%+

    **Response Format**:
    ```json
    {
      "stock_symbol": "NVDA",
      "sentiment_distribution": {
        "bullish": 75,
        "bearish": 15,
        "neutral": 10
      },
      "trend": "rising",
      "trend_change": 5.5,
      "volume_change": 120.3
    }
    ```
    """,
)
async def get_sentiment_stats(
    stock_symbol: str,
    time_range: TimeRangeEnum = Query(default=TimeRangeEnum.ONE_DAY),
    db: Annotated[AsyncSession, Depends(get_db)],
):
    service = SentimentService(db)
    stats = await service.get_stats(
        stock_symbol=stock_symbol,
        time_range=time_range.value,
    )
    return stats
```

#### Epic 3: 실시간성 (Real-time Alerts)

| User Story | API Endpoint | 메서드 | 설명 | 우선순위 |
|-----------|-------------|--------|------|---------|
| **US-3.1**: 중요 정보 알림 | `POST /api/v1/notifications/subscribe` | POST | FCM 토큰 등록 | P1 (Phase 1) |
| **US-3.2**: 부정적 의견 급증 알림 | `GET /api/v1/sentiment/alerts` | GET | 감정 급변 알림 조회 | P2 (Phase 2) |

```python
# API 스펙 예시: US-3.1 중요 정보 알림
# app/api/v1/notifications.py

from fastapi import APIRouter, Depends
from app.schemas.notification import NotificationSubscribeRequest

router = APIRouter()

@router.post(
    "/subscribe",
    status_code=201,
    summary="Push 알림 구독 (US-3.1)",
    description="""
    FCM 푸시 알림 구독

    **User Story**: US-3.1 중요 정보 알림 받기
    **Acceptance Criteria**:
    - Push 알림 전송
    - 알림 조건 설정 가능 (종목, 감정 변화, 인기도)
    - 게시물 등록 후 5분 이내 알림 전송
    - 알림 클릭 시 해당 게시물 이동

    **Request Body**:
    ```json
    {
      "fcm_token": "eCURJg...",
      "filters": {
        "stock_symbols": ["NVDA", "TSLA"],
        "sentiment_types": ["bullish"],
        "min_importance": 70
      }
    }
    ```
    """,
)
async def subscribe_notifications(
    request: NotificationSubscribeRequest,
    db: Annotated[AsyncSession, Depends(get_db)],
    current_user: Annotated[User, Depends(get_current_user)],
):
    service = NotificationService(db)
    await service.subscribe(
        user_id=current_user.id,
        fcm_token=request.fcm_token,
        filters=request.filters,
    )
    return {"success": True, "message": "알림이 설정되었어요"}
```

#### Epic 4: 통합 경험 (Integrated Experience)

| User Story | API Endpoint | 메서드 | 설명 | 우선순위 |
|-----------|-------------|--------|------|---------|
| **US-4.1**: 토스증권 포트폴리오 연동 | `POST /api/v1/portfolio/sync` | POST | 토스 API 동기화 | P1 (Phase 1) |
| **US-4.2**: 다중 플랫폼 통합 피드 | `GET /api/v1/feed` | GET | platforms 필터링 | P2 (Phase 2) |

```python
# API 스펙 예시: US-4.1 토스증권 포트폴리오 연동
# app/api/v1/portfolio.py

@router.post(
    "/sync",
    response_model=PortfolioSyncResponse,
    summary="토스증권 포트폴리오 동기화 (US-4.1)",
    description="""
    토스증권 API에서 포트폴리오 동기화

    **User Story**: US-4.1 토스증권 포트폴리오 연동
    **Acceptance Criteria**:
    - 토스증권 OAuth 인증 완료
    - 포트폴리오 자동 동기화 (매일 1회)
    - 수동 동기화 버튼 제공
    - 보유 종목 목록 표시

    **Technical Details**:
    - mTLS 인증서 사용 (/certs/client.crt, /certs/client.key)
    - Toss Securities API v1 사용
    - 동기화 주기: 일 1회 자동 + 수동 트리거

    **Response**:
    ```json
    {
      "stocks": [
        {
          "symbol": "NVDA",
          "quantity": 10,
          "avg_price": 450.50,
          "current_price": 485.20,
          "pnl": 347.00,
          "pnl_percent": 7.7
        }
      ],
      "last_synced_at": "2025-10-24T10:30:00Z"
    }
    ```
    """,
)
async def sync_portfolio(
    db: Annotated[AsyncSession, Depends(get_db)],
    current_user: Annotated[User, Depends(get_current_user)],
):
    service = PortfolioService(db)

    # Toss Securities API 호출 (mTLS)
    toss_client = TossClient(
        cert_path=settings.TOSS_MTLS_CERT_PATH,
        key_path=settings.TOSS_MTLS_KEY_PATH,
    )

    portfolio_data = await toss_client.get_portfolio(
        user_id=current_user.toss_user_id
    )

    # DB 저장
    portfolio = await service.sync_portfolio(
        user_id=current_user.id,
        portfolio_data=portfolio_data,
    )

    return portfolio
```

---

### 2. Functional Requirements → Backend 구현

#### FR-1: AI 번역 시스템

```python
# app/services/translation_service.py
from openai import AsyncOpenAI
from app.config import settings

class TranslationService:
    """
    FR-1: AI 번역 시스템

    Requirements:
    - FR-1.1: GPT-4 Turbo를 사용한 자동 번역
    - FR-1.2: 번역 품질 피드백 (👍/👎)
    - FR-1.3: 원문 비교 기능

    Acceptance Criteria:
    - 번역 시간: 평균 3초 이내
    - 번역 만족도: 80%+ (👍 비율)
    - 금융 용어 정확도: 95%+
    - 원문 링크 제공율: 100%
    """

    def __init__(self):
        self.client = AsyncOpenAI(api_key=settings.OPENAI_API_KEY)
        self.model = settings.OPENAI_MODEL  # "gpt-4-turbo"

    async def translate(
        self,
        text: str,
        context: str | None = None,
    ) -> str:
        """
        영어 → 한국어 번역

        Args:
            text: 번역할 영어 텍스트
            context: 금융 맥락 정보 (종목명, 플랫폼 등)

        Returns:
            번역된 한국어 텍스트
        """
        system_prompt = """
        당신은 금융 투자 커뮤니티 전문 번역가입니다.

        **번역 규칙**:
        1. 금융 용어는 정확하게 번역 (예: "bull market" → "강세장")
        2. 밈/속어는 맥락에 맞게 번역 (예: "diamond hands" → "다이아몬드 손 💎🙌")
        3. 이모지는 보존
        4. 숫자는 콤마 포함하여 보존 (예: "1,234.56")
        5. 티커 심볼은 그대로 보존 (예: "$NVDA", "$TSLA")

        **금융 용어 사전**:
        - "YOLO" → "욜로 (전재산 베팅)"
        - "diamond hands" → "다이아몬드 손 💎🙌 (장기 보유)"
        - "paper hands" → "종이손 📄🙌 (약한 의지)"
        - "to the moon" → "달까지 🚀 (급등)"
        - "ape" → "원숭이 🦍 (무모한 투자자)"
        - "tendies" → "텐디 (수익)"
        """

        user_prompt = f"""
        다음 Reddit 투자 커뮤니티 게시물을 한국어로 번역해주세요.

        **원문**:
        {text}

        **맥락**: {context or "일반 투자 게시물"}
        """

        response = await self.client.chat.completions.create(
            model=self.model,
            messages=[
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_prompt},
            ],
            max_tokens=settings.OPENAI_MAX_TOKENS,
            temperature=0.3,  # 일관성을 위해 낮은 temperature
        )

        translated = response.choices[0].message.content

        # 메트릭 수집
        await self._record_translation_metrics(
            original_text=text,
            translated_text=translated,
            model=self.model,
            tokens_used=response.usage.total_tokens,
            latency=response.response_ms,
        )

        return translated

    async def feedback(
        self,
        post_id: str,
        is_positive: bool,
        user_id: str,
    ) -> None:
        """
        FR-1.2: 번역 품질 피드백

        👍/👎 피드백을 저장하고 번역 품질 개선에 활용
        """
        await TranslationFeedbackRepository.create(
            post_id=post_id,
            user_id=user_id,
            is_positive=is_positive,
        )

        # 피드백 비율 계산 (캐싱)
        satisfaction_rate = await self._calculate_satisfaction_rate(post_id)

        # 목표: 80%+ 만족도
        if satisfaction_rate < 0.8:
            logger.warning(
                f"Low satisfaction rate for post {post_id}: {satisfaction_rate:.2%}"
            )
```

#### FR-2: 콘텐츠 요약 시스템

```python
# app/services/summarizer.py
from anthropic import AsyncAnthropic
from app.config import settings

class SummarizationService:
    """
    FR-2: 콘텐츠 요약 시스템

    Requirements:
    - FR-2.1: Claude 3.5 Sonnet 자동 요약
    - FR-2.2: 전체 보기 확장 기능

    Acceptance Criteria:
    - 요약 길이: 3-5줄 (150자 이내)
    - 핵심 정보 보존율: 90%+
    - 요약 만족도: 75%+
    - 요약 시간: 평균 5초 이내
    """

    def __init__(self):
        self.client = AsyncAnthropic(api_key=settings.ANTHROPIC_API_KEY)
        self.model = settings.ANTHROPIC_MODEL  # "claude-3-5-sonnet-20240229"

    async def summarize(
        self,
        text: str,
        stock_symbol: str | None = None,
    ) -> str:
        """
        장문 게시물 → 3줄 요약

        Args:
            text: 요약할 한국어 텍스트 (번역된 텍스트)
            stock_symbol: 종목 심볼 (맥락 정보)

        Returns:
            3-5줄 요약 (150자 이내)
        """
        system_prompt = """
        당신은 투자 정보 큐레이션 전문가입니다.

        **요약 규칙**:
        1. 3-5줄 이내 (150자 제한)
        2. 핵심 투자 인사이트만 포함
        3. 중요 수치는 반드시 보존 (예: "목표가 $500")
        4. 감정 표현은 제거 (객관적 사실만)
        5. 불렛 포인트 형식 사용

        **예시**:
        원문: "NVDA가 어제 실적 발표 후 10% 급등했습니다. 매출이 예상을 20% 상회..."
        요약:
        • NVDA 실적 발표 후 10% 급등
        • 매출 예상 20% 상회
        • 데이터센터 부문 강세
        """

        user_prompt = f"""
        다음 투자 게시물을 3줄로 요약해주세요.

        **종목**: {stock_symbol or "일반"}
        **본문**:
        {text}
        """

        response = await self.client.messages.create(
            model=self.model,
            max_tokens=200,  # 요약이므로 짧게
            messages=[
                {"role": "user", "content": user_prompt}
            ],
            system=system_prompt,
        )

        summary = response.content[0].text

        # 길이 검증 (150자 초과 시 재요약)
        if len(summary) > 150:
            logger.warning(f"Summary too long ({len(summary)} chars), retrying...")
            summary = await self._retry_summarize_shorter(text, stock_symbol)

        # 메트릭 수집
        await self._record_summary_metrics(
            original_length=len(text),
            summary_length=len(summary),
            compression_ratio=len(summary) / len(text),
            latency=response.response_ms,
        )

        return summary
```

#### FR-3: 감정 분석 시스템

```python
# app/services/sentiment_service.py
from transformers import AutoModelForSequenceClassification, AutoTokenizer
import torch

class SentimentAnalysisService:
    """
    FR-3: 감정 분석 시스템

    Requirements:
    - FR-3.1: FinBERT 게시물 감정 분석
    - FR-3.2: 종목별 감정 통계

    Acceptance Criteria:
    - 감정 분석 정확도: 80%+
    - 감정 통계 업데이트: 10분 이내
    - 알림 전송: 감정 급변 시 5분 이내
    """

    def __init__(self):
        self.model_name = settings.FINBERT_MODEL  # "ProsusAI/finbert"
        self.tokenizer = AutoTokenizer.from_pretrained(self.model_name)
        self.model = AutoModelForSequenceClassification.from_pretrained(self.model_name)
        self.device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
        self.model.to(self.device)

    async def analyze(
        self,
        text: str,
    ) -> dict[str, float]:
        """
        감정 분석: Bullish/Bearish/Neutral

        Args:
            text: 분석할 영어 텍스트 (원문)

        Returns:
            {
                "bullish": 0.75,
                "bearish": 0.15,
                "neutral": 0.10,
                "dominant": "bullish"
            }
        """
        # 토크나이징
        inputs = self.tokenizer(
            text,
            return_tensors="pt",
            truncation=True,
            max_length=512,
        ).to(self.device)

        # 추론
        with torch.no_grad():
            outputs = self.model(**inputs)
            probs = torch.nn.functional.softmax(outputs.logits, dim=-1)

        # FinBERT 라벨: [positive, negative, neutral]
        sentiment_scores = {
            "bullish": float(probs[0][0]),  # positive → bullish
            "bearish": float(probs[0][1]),  # negative → bearish
            "neutral": float(probs[0][2]),
        }

        # 가장 높은 감정
        dominant = max(sentiment_scores, key=sentiment_scores.get)
        sentiment_scores["dominant"] = dominant

        return sentiment_scores

    async def get_stats(
        self,
        stock_symbol: str,
        time_range: str = "24h",
    ) -> dict:
        """
        FR-3.2: 종목별 감정 통계

        Returns:
            {
                "sentiment_distribution": {"bullish": 75, "bearish": 15, "neutral": 10},
                "trend": "rising",
                "trend_change": 5.5,
                "volume_change": 120.3
            }
        """
        # Redis 캐싱 (10분 TTL)
        cache_key = f"sentiment:stats:{stock_symbol}:{time_range}"
        cached = await redis.get(cache_key)
        if cached:
            return json.loads(cached)

        # DB 쿼리: 시계열 감정 데이터
        posts = await PostRepository.get_by_stock_and_timerange(
            stock_symbol=stock_symbol,
            time_range=time_range,
        )

        # 감정 분포 계산
        sentiment_counts = {"bullish": 0, "bearish": 0, "neutral": 0}
        for post in posts:
            if post.sentiment:
                sentiment_counts[post.sentiment.type] += 1

        total = sum(sentiment_counts.values())
        distribution = {
            k: round(v / total * 100, 1) if total > 0 else 0
            for k, v in sentiment_counts.items()
        }

        # 트렌드 계산 (이전 기간 대비 변화)
        prev_stats = await self._get_previous_period_stats(stock_symbol, time_range)
        trend_change = distribution["bullish"] - prev_stats["bullish"]

        trend = "rising" if trend_change > 5 else "falling" if trend_change < -5 else "stable"

        # 언급량 변화
        volume_change = (len(posts) / prev_stats["post_count"] - 1) * 100 if prev_stats["post_count"] > 0 else 0

        stats = {
            "sentiment_distribution": distribution,
            "trend": trend,
            "trend_change": round(trend_change, 1),
            "volume_change": round(volume_change, 1),
        }

        # 캐싱
        await redis.setex(cache_key, 600, json.dumps(stats))  # 10분 TTL

        return stats
```

#### FR-7: Plan 제한 관리

```python
# app/services/plan_service.py
from enum import Enum

class PlanType(str, Enum):
    FREE = "free"
    PREMIUM = "premium"
    PRO = "pro"

class PlanLimits:
    """
    FR-7: Plan 제한 관리

    Free Plan:
    - 일 5개 게시물
    - 광고 포함
    - Push 알림 X
    - 포트폴리오 동기화 X

    Premium Plan (₩4,900/월):
    - 일 50개 게시물
    - 광고 제거
    - Push 알림 O
    - 포트폴리오 동기화 O

    Pro Plan (₩9,900/월):
    - 무제한 게시물
    - 광고 제거
    - Push 알림 O
    - 포트폴리오 동기화 O
    - Discord 독점 피드 O
    - 감정 통계 O
    """

    LIMITS = {
        PlanType.FREE: {
            "posts_per_day": 5,
            "show_ads": True,
            "push_notifications": False,
            "portfolio_sync": False,
            "discord_exclusive": False,
            "sentiment_stats": False,
        },
        PlanType.PREMIUM: {
            "posts_per_day": 50,
            "show_ads": False,
            "push_notifications": True,
            "portfolio_sync": True,
            "discord_exclusive": False,
            "sentiment_stats": False,
        },
        PlanType.PRO: {
            "posts_per_day": float("inf"),
            "show_ads": False,
            "push_notifications": True,
            "portfolio_sync": True,
            "discord_exclusive": True,
            "sentiment_stats": True,
        },
    }

    @classmethod
    def check_limit(
        cls,
        user_plan: PlanType,
        feature: str,
    ) -> bool:
        """
        Plan 제한 확인

        Args:
            user_plan: 유저의 Plan 타입
            feature: 확인할 기능 (예: "push_notifications")

        Returns:
            True if allowed, False otherwise
        """
        return cls.LIMITS[user_plan].get(feature, False)

    @classmethod
    async def check_daily_limit(
        cls,
        user_id: str,
        user_plan: PlanType,
    ) -> tuple[bool, int]:
        """
        일일 게시물 조회 제한 확인

        Returns:
            (is_allowed, remaining_count)
        """
        limit = cls.LIMITS[user_plan]["posts_per_day"]

        # 무제한이면 패스
        if limit == float("inf"):
            return True, -1

        # Redis에서 오늘 사용량 조회
        cache_key = f"usage:{user_id}:posts:{date.today()}"
        used = await redis.get(cache_key) or 0
        used = int(used)

        is_allowed = used < limit
        remaining = max(0, limit - used)

        return is_allowed, remaining

# API 엔드포인트에서 사용
@router.get("/feed")
async def get_feed(
    current_user: User = Depends(get_current_user),
    ...
):
    # Plan 제한 확인
    is_allowed, remaining = await PlanLimits.check_daily_limit(
        user_id=current_user.id,
        user_plan=current_user.plan_type,
    )

    if not is_allowed:
        raise HTTPException(
            status_code=429,
            detail={
                "code": "DAILY_LIMIT_EXCEEDED",
                "message": f"일일 조회 한도를 초과했어요. Premium으로 업그레이드하시겠어요?",
                "upgrade_url": "/pricing",
            },
        )

    # 사용량 증가
    await redis.incr(f"usage:{current_user.id}:posts:{date.today()}")
    await redis.expire(f"usage:{current_user.id}:posts:{date.today()}", 86400)  # 24시간

    # 피드 조회
    ...
```

---

### 3. Non-Functional Requirements → Backend 구현

#### NFR-1: 성능 요구사항

```python
# app/core/performance.py

"""
NFR-1: 성능 요구사항

Targets:
- FCP (First Contentful Paint): < 1.5s
- LCP (Largest Contentful Paint): < 2.5s
- API p95 Latency: < 500ms
- Uptime: 99.9%

Backend Optimization:
1. Database Query Optimization
2. Redis Caching
3. Connection Pooling
4. Async I/O
"""

# 1. Database Query Optimization
from sqlalchemy import select
from sqlalchemy.orm import selectinload

# ❌ N+1 Query 문제
posts = await db.execute(select(Post))
for post in posts:
    sentiment = post.sentiment  # 추가 쿼리 발생

# ✅ Eager Loading으로 해결
posts = await db.execute(
    select(Post)
    .options(selectinload(Post.sentiment))  # JOIN으로 한번에 로드
    .options(selectinload(Post.stock))
)

# 2. Redis Caching Strategy
from app.core.cache import cache

@cache(ttl=300)  # 5분 캐싱
async def get_feed(filter_params, page, page_size):
    """
    피드 조회 캐싱

    Cache Key Format: feed:{stock_symbols}:{platforms}:{page}
    TTL: 5분 (실시간성 고려)
    """
    ...

@cache(ttl=600)  # 10분 캐싱
async def get_sentiment_stats(stock_symbol, time_range):
    """
    감정 통계 캐싱

    Cache Key Format: sentiment:stats:{symbol}:{time_range}
    TTL: 10분
    """
    ...

# 3. Connection Pooling
from sqlalchemy.ext.asyncio import create_async_engine

engine = create_async_engine(
    settings.DATABASE_URL,
    pool_size=20,        # 동시 연결 수
    max_overflow=10,     # 추가 연결 수
    pool_pre_ping=True,  # 연결 유효성 검사
    pool_recycle=3600,   # 1시간마다 연결 재생성
    echo=False,
)

# 4. Async I/O for External APIs
import asyncio

# ❌ 순차 처리 (느림)
translation = await translate(text)      # 3초
summary = await summarize(translation)   # 5초
sentiment = await analyze(text)          # 2초
# Total: 10초

# ✅ 병렬 처리 (빠름)
translation, sentiment = await asyncio.gather(
    translate(text),      # 3초
    analyze(text),        # 2초
)
summary = await summarize(translation)   # 5초
# Total: 8초 (병렬화로 2초 단축)
```

#### NFR-2: 확장성 (Scalability)

```python
# app/core/scalability.py

"""
NFR-2: 확장성 요구사항

Targets:
- 동시 접속자: 10K+ users
- 처리량: 1K requests/sec
- Auto Scaling: CPU 70% 기준

Backend Scalability:
1. Horizontal Scaling (ECS Fargate)
2. Database Sharding
3. Message Queue (Celery + RabbitMQ)
4. CDN (CloudFront)
"""

# 1. Horizontal Scaling Configuration
# docker-compose.yml
services:
  api:
    image: community-feed-api:latest
    deploy:
      replicas: 4  # 4개 컨테이너
      resources:
        limits:
          cpus: '1.0'
          memory: 2G
    environment:
      - WORKERS=4  # Uvicorn workers per container

# AWS ECS Task Definition
{
  "family": "community-feed-api",
  "cpu": "1024",  # 1 vCPU
  "memory": "2048",  # 2GB
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "containerDefinitions": [
    {
      "name": "api",
      "image": "community-feed-api:latest",
      "portMappings": [{"containerPort": 8000}]
    }
  ]
}

# Auto Scaling Policy
{
  "targetTrackingScalingPolicyConfiguration": {
    "targetValue": 70.0,  # CPU 70% 목표
    "predefinedMetricSpecification": {
      "predefinedMetricType": "ECSServiceAverageCPUUtilization"
    },
    "scaleOutCooldown": 60,  # 스케일 아웃 후 60초 대기
    "scaleInCooldown": 300   # 스케일 인 후 300초 대기
  }
}

# 2. Database Read Replica
from sqlalchemy.ext.asyncio import create_async_engine

# Master (Write)
master_engine = create_async_engine(settings.DATABASE_URL)

# Read Replica (Read)
replica_engine = create_async_engine(settings.DATABASE_REPLICA_URL)

class DatabaseRouter:
    """
    Read/Write 분리
    """
    @staticmethod
    def get_engine(operation: str):
        if operation == "write":
            return master_engine
        else:
            return replica_engine  # Read 작업은 Replica로

# 3. Celery Task Queue
from celery import Celery

celery_app = Celery(
    "community_feed",
    broker=settings.CELERY_BROKER_URL,  # RabbitMQ
    backend=settings.CELERY_RESULT_BACKEND,  # Redis
)

@celery_app.task(bind=True, max_retries=3)
def collect_reddit_posts(self, subreddit: str):
    """
    백그라운드 작업: Reddit 게시물 수집

    - 주기: 5분마다
    - 재시도: 최대 3회
    - 타임아웃: 10분
    """
    try:
        posts = reddit_client.get_posts(subreddit)
        for post in posts:
            # DB 저장
            # AI 번역/요약/감정분석 (비동기)
            translate_and_analyze.delay(post.id)
    except Exception as exc:
        self.retry(exc=exc, countdown=60)  # 1분 후 재시도
```

#### NFR-4: 보안 (Security)

```python
# app/core/security.py

"""
NFR-4: 보안 요구사항

Requirements:
- HTTPS only
- mTLS for Toss API
- Rate Limiting
- Input Validation
- AES-256 Encryption
"""

# 1. mTLS Client for Toss Securities API
import httpx
from pathlib import Path

class TossClient:
    """
    Toss Securities API mTLS 클라이언트

    - 클라이언트 인증서: /certs/client.crt
    - 클라이언트 키: /certs/client.key
    - 서버 CA: /certs/ca.crt
    """

    def __init__(self):
        self.base_url = settings.TOSS_API_BASE_URL
        self.cert_path = Path(settings.TOSS_MTLS_CERT_PATH)
        self.key_path = Path(settings.TOSS_MTLS_KEY_PATH)

        # mTLS 클라이언트
        self.client = httpx.AsyncClient(
            base_url=self.base_url,
            cert=(str(self.cert_path), str(self.key_path)),
            verify=True,  # 서버 인증서 검증
            timeout=30.0,
        )

    async def get_portfolio(self, user_id: str) -> dict:
        """
        포트폴리오 조회 (mTLS 인증)
        """
        response = await self.client.get(
            f"/api/v1/portfolio/{user_id}",
            headers={
                "App-ID": settings.TOSS_APP_ID,
                "Content-Type": "application/json",
            },
        )
        response.raise_for_status()
        return response.json()

# 2. Rate Limiting Middleware
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.get("/api/v1/feed")
@limiter.limit("60/minute")  # 분당 60 요청 제한
async def get_feed(request: Request, ...):
    ...

# User별 Rate Limiting (인증된 사용자)
from slowapi.util import get_remote_address

def rate_limit_key(request: Request):
    """
    인증된 사용자: user_id 기준
    비인증 사용자: IP 기준
    """
    if hasattr(request.state, "user"):
        return f"user:{request.state.user.id}"
    return get_remote_address(request)

@app.get("/api/v1/portfolio")
@limiter.limit("10/minute", key_func=rate_limit_key)  # 인증 사용자 분당 10 요청
async def get_portfolio(request: Request, ...):
    ...

# 3. Input Validation (Pydantic)
from pydantic import BaseModel, Field, validator

class FeedFilterParams(BaseModel):
    """
    입력 검증: SQL Injection, XSS 방지
    """
    stock_symbols: list[str] | None = Field(default=None, max_items=10)

    @validator("stock_symbols")
    def validate_symbols(cls, v):
        """
        종목 심볼 검증: 대문자 + 최대 5자
        """
        if v:
            for symbol in v:
                if not symbol.isupper() or len(symbol) > 5:
                    raise ValueError(f"Invalid stock symbol: {symbol}")
        return v

# 4. Sensitive Data Encryption
from cryptography.fernet import Fernet

class EncryptionService:
    """
    민감 데이터 암호화 (AES-256)

    - 토스증권 Access Token
    - FCM Token
    """

    def __init__(self):
        self.cipher = Fernet(settings.ENCRYPTION_KEY.encode())

    def encrypt(self, data: str) -> str:
        """암호화"""
        return self.cipher.encrypt(data.encode()).decode()

    def decrypt(self, encrypted: str) -> str:
        """복호화"""
        return self.cipher.decrypt(encrypted.encode()).decode()

# DB 저장 시 암호화
from sqlalchemy import Column, String, TypeDecorator

class EncryptedString(TypeDecorator):
    """
    자동 암호화 컬럼
    """
    impl = String
    cache_ok = True

    def process_bind_param(self, value, dialect):
        if value is not None:
            return encryption_service.encrypt(value)
        return value

    def process_result_value(self, value, dialect):
        if value is not None:
            return encryption_service.decrypt(value)
        return value

# 모델에서 사용
class User(Base):
    ...
    toss_access_token = Column(EncryptedString(500))  # 자동 암호화
    fcm_token = Column(EncryptedString(500))
```

#### NFR-6: 법률 및 규제 준수

```python
# app/core/legal.py

"""
NFR-6: 법률 및 규제 준수

Requirements:
- NFR-6.1: Fair Use Compliance (원문 링크 필수)
- NFR-6.2: GDPR/개인정보보호법 준수
- NFR-6.3: 투자 조언 면책 조항
"""

# NFR-6.1: Fair Use - 원문 링크 필수 제공
class PostResponse(BaseModel):
    """
    게시물 응답 스키마

    Fair Use Compliance:
    - original_url 필드는 항상 제공되어야 함
    - 번역/요약은 2차 저작물로 원문 링크 필수
    """
    id: UUID
    title_ko: str
    content_ko: str
    summary: str
    original_url: HttpUrl  # ✅ 필수 필드
    platform: PlatformEnum
    ...

    @validator("original_url")
    def validate_original_url(cls, v):
        """
        원문 URL 필수 검증
        """
        if v is None:
            raise ValueError("original_url is required for Fair Use compliance")
        return v

# NFR-6.2: GDPR 준수 - 개인정보 처리
class GDPRService:
    """
    GDPR/개인정보보호법 준수

    - 데이터 최소 수집
    - 명시적 동의
    - 삭제 요청 처리
    """

    @staticmethod
    async def request_data_deletion(user_id: str):
        """
        사용자 데이터 삭제 요청 처리

        - 30일 이내 삭제 완료
        - 법적 보관 의무 데이터 제외
        """
        # 유저 데이터 soft delete
        await UserRepository.soft_delete(user_id)

        # 개인정보 익명화
        await UserRepository.anonymize(user_id)

        # 로그 기록
        logger.info(f"GDPR deletion request for user {user_id}")

        # 30일 후 hard delete 스케줄링
        delete_user_data.apply_async(
            args=[user_id],
            countdown=30 * 24 * 3600,  # 30일
        )

# NFR-6.3: 투자 조언 면책 조항
DISCLAIMER = """
⚠️ 투자 유의사항

본 서비스가 제공하는 정보는 투자 판단에 참고용으로만 활용하시기 바랍니다.

• 본 정보는 투자 조언이 아닙니다
• 투자 결정 및 그 결과에 대한 책임은 투자자 본인에게 있습니다
• 커뮤니티 의견은 개인의 주관적 견해일 수 있습니다
• 과거 수익률이 미래 수익률을 보장하지 않습니다

투자에는 원금 손실의 위험이 있으니 신중히 판단하시기 바랍니다.
"""

@router.get("/feed")
async def get_feed(...):
    """
    피드 조회 API

    Response Header에 면책 조항 포함
    """
    response = PaginatedResponse.create(...)

    # 면책 조항 헤더
    return JSONResponse(
        content=response.dict(),
        headers={
            "X-Disclaimer": DISCLAIMER,
        },
    )
```

---

### 4. 다음 단계

**완료된 문서**:
- ✅ 개발기획서_1_Frontend_Next.js_구조.md (PRD 요구사항 반영)
- ✅ 개발기획서_2_Backend_FastAPI_구조.md (PRD 요구사항 반영)

**남은 작업**:
- ⏳ 개발기획서_3_UIUX_TDS_Mobile_가이드.md (PRD 요구사항 반영 예정)
- ⏳ 개발기획서_4_AI_ML_파이프라인.md (PRD 요구사항 반영 예정)
- ⏳ 개발기획서_5_Infrastructure_배포.md (PRD 요구사항 반영 예정)
