# 해외증권 커뮤니티 피드 - MVP 출시 종합 작업 계획

> **프로젝트명**: 글로벌 주식 커뮤니티 피드 (영차 개미)
> **타겟 플랫폼**: 토스 앱인토스 (Apps-in-Toss)
> **예상 기간**: 5.5개월 (MVP 출시까지)
> **작성일**: 2025-10-22
> **버전**: 1.0

---

## 📋 목차

1. [프로젝트 개요](#프로젝트-개요)
2. [Phase 0: 프로젝트 준비 (1주)](#phase-0-프로젝트-준비-1주)
3. [Phase 1: 기반 구축 (2주)](#phase-1-기반-구축-2주)
4. [Phase 2: MVP 핵심 기능 개발 (8주)](#phase-2-mvp-핵심-기능-개발-8주)
5. [Phase 3: 베타 테스트 (4주)](#phase-3-베타-테스트-4주)
6. [Phase 4: 정식 출시 준비 (2주)](#phase-4-정식-출시-준비-2주)
7. [Phase 5: 런칭 및 모니터링 (1주)](#phase-5-런칭-및-모니터링-1주)
8. [리소스 계획](#리소스-계획)
9. [리스크 관리](#리스크-관리)
10. [성공 지표 (KPI)](#성공-지표-kpi)

---

## 프로젝트 개요

### 🎯 핵심 목표
**"Reddit, Twitter, Stocktwits의 실시간 투자자 토론을 AI가 한글로 번역하여 내 보유 종목 중심으로 큐레이션하는 서비스"**

### 💡 차별화 포인트
- **Blue Ocean**: 한국 최초 해외 커뮤니티 한글 번역 서비스
- **Zero CAC**: 토스 3000만 유저 무료 진입
- **토스 시너지**: 토스증권 API 연동 → 포트폴리오 자동 파악
- **AI 품질**: GPT-4 번역 + Claude 요약

### 📊 시장 검증
- **TAM**: 토스증권 5백만 유저, 120조원 해외주식 시장
- **#1 Pain Point**: "Bloomberg는 영어라 읽기 힘들어요" (언어 장벽)
- **성공 확률**: 80%+ (니즈 검증 완료, 경쟁 공백 존재)

### 🎯 MVP 목표
- **기간**: 5.5개월
- **예산**: ₩85-100M
- **타겟**: 베타 유저 500명 → MAU 10,000명
- **수익**: 정식 출시 후 3개월 내 MRR ₩5M

---

## Phase 0: 프로젝트 준비 (1주)

### Week 1: 환경 설정 및 사전 준비

#### 📌 Task 0.1: 프로젝트 인프라 설정
**담당**: DevOps 팀 / 개발 리드
**기간**: 2일

**세부 작업**:
- [ ] 토스 앱인토스 개발자 등록
  - 앱인토스 콘솔 접속 및 계정 생성
  - 프로젝트 등록: "글로벌 주식 커뮤니티"
  - 앱 ID 발급 확인
- [ ] mTLS 인증서 발급 신청
  - CSR 생성
  - 토스 콘솔에서 인증서 발급 신청
  - 발급 완료 대기 (영업일 3-5일)
- [ ] Git 저장소 설정
  - GitHub/GitLab 프라이빗 저장소 생성
  - Branch 전략 수립 (main, develop, feature/*)
  - CI/CD 파이프라인 기본 설정
- [ ] 프로젝트 문서 저장소 생성
  - Notion/Confluence 워크스페이스 설정
  - 기술 스택 문서화
  - 개발 가이드 문서 작성

**완료 기준**:
- ✅ 토스 앱인토스 계정 생성 완료
- ✅ mTLS 인증서 발급 신청 완료
- ✅ Git 저장소 생성 및 초기 커밋
- ✅ 프로젝트 문서 워크스페이스 구축

---

#### 📌 Task 0.2: 외부 API 계정 생성
**담당**: Backend 개발자
**기간**: 2일

**세부 작업**:
- [ ] Reddit API 키 발급
  - Reddit Developer Portal 접속
  - 앱 등록: "GlobalStockFeed"
  - Client ID, Client Secret 발급
  - API 요청 제한 확인 (월 100만 요청)
- [ ] Twitter/X API 키 발급
  - Twitter Developer Portal 가입
  - 앱 등록 (Elevated Access 신청)
  - API Key, API Secret 발급
  - 비용: Free Tier → Basic ($100/월) 검토
- [ ] Stocktwits API 계정 생성
  - Stocktwits Developer 가입
  - API Token 발급
- [ ] OpenAI API 계정 생성
  - OpenAI Platform 가입
  - API Key 발급
  - Billing 설정 (월 예산 설정)
- [ ] Anthropic API 계정 생성
  - Anthropic Console 가입
  - API Key 발급
  - Claude 3.5 Sonnet 액세스 확인
- [ ] AWS 계정 설정
  - IAM 사용자 생성
  - S3 버킷 생성 (이미지/캐시용)
  - RDS PostgreSQL 인스턴스 생성 (Dev 환경)
  - ElastiCache Redis 생성

**완료 기준**:
- ✅ 모든 API 키 발급 완료 및 문서화
- ✅ AWS 기본 인프라 구축 완료
- ✅ API 키 암호화 저장 (AWS Secrets Manager)

---

#### 📌 Task 0.3: 개발 환경 구축
**담당**: Frontend + Backend 개발자
**기간**: 2일

**세부 작업**:
- [ ] 로컬 개발 환경 설정
  - Node.js 18+ 설치
  - Python 3.11+ 설치
  - Docker Desktop 설치
- [ ] Next.js 프로젝트 초기화
  ```bash
  npx create-next-app@latest community-feed --typescript --tailwind --app --no-src-dir --import-alias "@/*"
  ```
- [ ] TDS Mobile 설치
  ```bash
  npm install @toss/tds-mobile @toss/tds-mobile-ait @emotion/react@^11
  ```
- [ ] Granite 설정
  ```bash
  npm install @apps-in-toss/web-framework
  npx granite init
  ```
- [ ] Backend FastAPI 프로젝트 초기화
  ```bash
  poetry new community-feed-api
  poetry add fastapi uvicorn pydantic sqlalchemy asyncpg redis
  ```
- [ ] Docker Compose 설정
  ```yaml
  services:
    postgres:
      image: postgres:15
    redis:
      image: redis:7
    backend:
      build: ./backend
    frontend:
      build: ./frontend
  ```

**완료 기준**:
- ✅ Next.js + TDS Mobile 로컬 실행 확인
- ✅ Granite 샌드박스 실행 확인
- ✅ FastAPI 서버 실행 확인
- ✅ Docker Compose 전체 스택 실행 확인

---

#### 📌 Task 0.4: 프로젝트 팀 온보딩
**담당**: 프로젝트 매니저
**기간**: 1일

**세부 작업**:
- [ ] 팀 킥오프 미팅
  - 프로젝트 비전 공유
  - 역할 및 책임 명확화
  - 커뮤니케이션 채널 설정 (Slack/Discord)
- [ ] 개발 워크플로우 교육
  - Git Flow 전략 설명
  - PR 리뷰 프로세스
  - 코드 스타일 가이드 공유
- [ ] 앱인토스 개발 가이드 스터디
  - `앱인토스_개발팀_가이드.md` 리뷰
  - `앱인토스_UIUX팀_가이드.md` 리뷰
  - TDS Mobile 컴포넌트 학습
- [ ] 프로젝트 문서 공유
  - PRD 문서 공유 및 리뷰
  - 니즈 분석 보고서 공유
  - 기술 스택 문서 공유

**완료 기준**:
- ✅ 전 팀원이 프로젝트 비전 이해
- ✅ 개발 환경 구축 완료
- ✅ 첫 번째 Daily Standup 완료

---

## Phase 1: 기반 구축 (2주)

### Week 2-3: 아키텍처 설계 및 기반 인프라

#### 📌 Task 1.1: 프로젝트 구조 설정
**담당**: Frontend 리드
**기간**: 2일

**세부 작업**:
- [ ] Next.js 디렉토리 구조 생성
  ```
  community-feed/
  ├── app/
  │   ├── layout.tsx
  │   ├── page.tsx
  │   ├── providers.tsx
  │   └── error.tsx
  ├── components/
  │   ├── common/
  │   ├── feed/
  │   └── layout/
  ├── lib/
  │   ├── api/
  │   ├── utils/
  │   ├── hooks/
  │   └── constants/
  ├── store/
  ├── types/
  ├── config/
  └── tests/
  ```
- [ ] TDSMobileAITProvider 설정
  ```tsx
  // app/providers.tsx
  import { TDSMobileAITProvider } from '@toss/tds-mobile-ait';

  export default function Providers({ children }) {
    return (
      <TDSMobileAITProvider>
        {children}
      </TDSMobileAITProvider>
    );
  }
  ```
- [ ] 환경변수 파일 생성
  - `.env.example` 템플릿 작성
  - `.env.local` 로컬 설정
  - `config/env.ts` 검증 로직
- [ ] TypeScript 설정 최적화
  - `tsconfig.json` 경로 alias 설정
  - Strict mode 활성화

**완료 기준**:
- ✅ 디렉토리 구조 생성 완료
- ✅ TDS Provider 정상 작동
- ✅ 환경변수 시스템 구축
- ✅ TypeScript 컴파일 에러 0개

---

#### 📌 Task 1.2: Backend API 기반 구조
**담당**: Backend 리드
**기간**: 3일

**세부 작업**:
- [ ] FastAPI 프로젝트 구조 생성
  ```
  backend/
  ├── app/
  │   ├── api/
  │   │   └── v1/
  │   ├── core/
  │   │   ├── config.py
  │   │   ├── security.py
  │   │   └── logger.py
  │   ├── models/
  │   ├── services/
  │   └── main.py
  ├── tests/
  └── alembic/
  ```
- [ ] PostgreSQL 데이터베이스 스키마 설계
  ```sql
  CREATE TABLE posts (
    id UUID PRIMARY KEY,
    ticker VARCHAR(10),
    source VARCHAR(50),
    title TEXT,
    content TEXT,
    summary TEXT,
    sentiment VARCHAR(20),
    upvotes INT,
    comments INT,
    published_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
  );

  CREATE TABLE users (
    id UUID PRIMARY KEY,
    toss_user_key VARCHAR(255),
    portfolio JSONB,
    created_at TIMESTAMP DEFAULT NOW()
  );
  ```
- [ ] Redis 캐싱 전략 설계
  - 포트폴리오 캐시: 1시간 TTL
  - 번역 결과: 24시간 TTL
  - 피드 목록: 15분 TTL
- [ ] API 라우팅 구조 설정
  ```python
  # app/api/v1/router.py
  from fastapi import APIRouter

  router = APIRouter()

  @router.post("/portfolio/sync")
  async def sync_portfolio():
      pass

  @router.get("/feed")
  async def get_feed():
      pass
  ```

**완료 기준**:
- ✅ FastAPI 서버 실행 확인
- ✅ PostgreSQL 연결 성공
- ✅ Redis 연결 성공
- ✅ 기본 API 엔드포인트 테스트 통과

---

#### 📌 Task 1.3: 로깅 및 에러 핸들링 시스템
**담당**: Backend + Frontend 개발자
**기간**: 2일

**세부 작업**:
- [ ] Frontend Logger 구현
  ```typescript
  // lib/utils/logger.ts
  class Logger {
    debug(message: string, context?: any) { }
    info(message: string, context?: any) { }
    warn(message: string, context?: any) { }
    error(message: string, context?: any) { }
  }
  export const logger = new Logger();
  ```
- [ ] Backend Logger 구현
  ```python
  # app/core/logger.py
  import structlog

  logger = structlog.get_logger()
  ```
- [ ] 에러 핸들링 시스템
  ```typescript
  // lib/utils/error.ts
  export class AppError extends Error {
    constructor(
      message: string,
      public code: string,
      public statusCode: number
    ) { }
  }
  ```
- [ ] Error Boundary 컴포넌트
  ```tsx
  // components/common/ErrorBoundary.tsx
  export class ErrorBoundary extends Component {
    componentDidCatch(error, errorInfo) {
      logger.error('ErrorBoundary', { error, errorInfo });
    }
  }
  ```

**완료 기준**:
- ✅ 로그가 구조화되어 출력됨
- ✅ 에러 발생 시 자동 로깅
- ✅ Error Boundary 정상 작동

---

#### 📌 Task 1.4: 토스증권 API 연동
**담당**: Backend 개발자
**기간**: 3일

**세부 작업**:
- [ ] mTLS 인증서 설치
  - 발급된 인증서 다운로드
  - 서버에 인증서 설치
  - HTTPS 통신 테스트
- [ ] 토스증권 포트폴리오 API 연동
  ```python
  # app/services/toss.py
  import httpx

  async def get_portfolio(user_key: str):
      async with httpx.AsyncClient(cert=cert_path) as client:
          response = await client.get(
              "https://apps-in-toss-api.toss.im/portfolio",
              headers={"Authorization": f"Bearer {user_key}"}
          )
          return response.json()
  ```
- [ ] 보유 종목 티커 추출 로직
  ```python
  def extract_tickers(portfolio: dict) -> List[str]:
      """토스증권 포트폴리오에서 미국 주식 티커 추출"""
      tickers = []
      for holding in portfolio.get("holdings", []):
          if holding["market"] == "US":
              tickers.append(holding["ticker"])
      return tickers
  ```
- [ ] API 응답 캐싱
  - Redis에 1시간 캐싱
  - 사용자별 캐시 키 생성

**완료 기준**:
- ✅ mTLS 인증서 통신 성공
- ✅ 포트폴리오 조회 API 성공
- ✅ 티커 추출 로직 테스트 통과
- ✅ 캐싱 정상 작동

---

## Phase 2: MVP 핵심 기능 개발 (8주)

### Week 4-5: 데이터 수집 파이프라인

#### 📌 Task 2.1: Reddit API 연동
**담당**: Backend 개발자
**기간**: 3일

**세부 작업**:
- [ ] PRAW (Python Reddit API Wrapper) 설치
  ```bash
  poetry add praw
  ```
- [ ] Reddit 클라이언트 초기화
  ```python
  # app/services/reddit.py
  import praw

  reddit = praw.Reddit(
      client_id=settings.REDDIT_CLIENT_ID,
      client_secret=settings.REDDIT_CLIENT_SECRET,
      user_agent="GlobalStockFeed/1.0"
  )
  ```
- [ ] Subreddit 데이터 수집
  ```python
  async def fetch_posts(ticker: str, subreddit: str = "wallstreetbets"):
      posts = reddit.subreddit(subreddit).search(
          query=f"${ticker}",
          time_filter="hour",
          limit=50
      )
      return [post for post in posts if post.score > 100]
  ```
- [ ] 데이터 필터링 및 저장
  - 최소 좋아요 100개 이상
  - 최소 댓글 20개 이상
  - 중복 제거 (URL 기준)
  - PostgreSQL에 저장

**완료 기준**:
- ✅ Reddit API 연결 성공
- ✅ r/wallstreetbets, r/stocks 데이터 수집
- ✅ 데이터베이스에 저장 확인

---

#### 📌 Task 2.2: Twitter/X API 연동
**담당**: Backend 개발자
**기간**: 3일

**세부 작업**:
- [ ] Tweepy 설치
  ```bash
  poetry add tweepy
  ```
- [ ] Twitter 클라이언트 초기화
  ```python
  # app/services/twitter.py
  import tweepy

  client = tweepy.Client(
      bearer_token=settings.TWITTER_BEARER_TOKEN
  )
  ```
- [ ] 트윗 검색 및 수집
  ```python
  async def fetch_tweets(ticker: str):
      tweets = client.search_recent_tweets(
          query=f"${ticker} lang:en",
          max_results=100,
          tweet_fields=["created_at", "public_metrics"]
      )
      return tweets.data
  ```
- [ ] 필터링 및 저장
  - 최소 리트윗 50개 이상
  - 최소 좋아요 200개 이상
  - 스팸 필터링

**완료 기준**:
- ✅ Twitter API 연결 성공
- ✅ 트윗 데이터 수집
- ✅ 데이터베이스에 저장

---

#### 📌 Task 2.3: Stocktwits API 연동
**담당**: Backend 개발자
**기간**: 2일

**세부 작업**:
- [ ] Stocktwits API 클라이언트
  ```python
  # app/services/stocktwits.py
  import httpx

  async def fetch_stocktwits(ticker: str):
      async with httpx.AsyncClient() as client:
          response = await client.get(
              f"https://api.stocktwits.com/api/2/streams/symbol/{ticker}.json"
          )
          return response.json()
  ```
- [ ] 심리 지수 계산
  ```python
  def calculate_sentiment_index(messages: List[dict]):
      bullish = sum(1 for m in messages if m["sentiment"] == "Bullish")
      bearish = sum(1 for m in messages if m["sentiment"] == "Bearish")
      total = bullish + bearish
      return {
          "bullish": round(bullish / total * 100),
          "bearish": round(bearish / total * 100),
          "neutral": round((total - bullish - bearish) / total * 100)
      }
  ```

**완료 기준**:
- ✅ Stocktwits API 연결 성공
- ✅ 심리 지수 계산 정확도 검증

---

#### 📌 Task 2.4: 데이터 수집 스케줄러
**담당**: Backend 개발자
**기간**: 2일

**세부 작업**:
- [ ] Celery + RabbitMQ 설정
  ```bash
  poetry add celery rabbitmq
  ```
- [ ] 주기적 작업 정의
  ```python
  # app/tasks/collector.py
  from celery import Celery

  app = Celery("tasks", broker="pyamqp://guest@localhost//")

  @app.task
  def collect_reddit_data():
      # 15분마다 실행
      pass

  @app.task
  def collect_twitter_data():
      # 15분마다 실행
      pass
  ```
- [ ] Celery Beat 스케줄 설정
  ```python
  app.conf.beat_schedule = {
      "collect-reddit-every-15-min": {
          "task": "app.tasks.collector.collect_reddit_data",
          "schedule": 900.0,  # 15분
      },
  }
  ```

**완료 기준**:
- ✅ Celery 워커 실행 확인
- ✅ 스케줄대로 작업 실행 확인
- ✅ 에러 로깅 정상 작동

---

### Week 6-8: AI 번역 & 요약 파이프라인

#### 📌 Task 2.5: OpenAI GPT-4 번역 시스템
**담당**: ML 엔지니어
**기간**: 4일

**세부 작업**:
- [ ] OpenAI SDK 설치 및 설정
  ```bash
  poetry add openai
  ```
- [ ] GPT-4 번역 함수
  ```python
  # app/services/translator.py
  from openai import AsyncOpenAI

  client = AsyncOpenAI(api_key=settings.OPENAI_API_KEY)

  async def translate_to_korean(text: str) -> str:
      response = await client.chat.completions.create(
          model="gpt-4-turbo",
          messages=[
              {
                  "role": "system",
                  "content": "금융 전문 번역가. 주식 투자 맥락 유지하며 자연스러운 한국어로 번역."
              },
              {
                  "role": "user",
                  "content": f"Translate to Korean:\n{text}"
              }
          ],
          max_tokens=500,
          temperature=0.3
      )
      return response.choices[0].message.content
  ```
- [ ] 번역 품질 검증
  - 샘플 데이터 100개 번역
  - 품질 평가 (1-5 스케일)
  - 목표: 평균 4.0 이상
- [ ] 번역 캐싱
  - Redis에 24시간 캐싱
  - 동일 텍스트 재번역 방지
- [ ] 비용 최적화
  - 배치 처리 (10개씩 묶어서 요청)
  - 토큰 수 제한 (최대 500 토큰)
  - 월 예산 모니터링

**완료 기준**:
- ✅ GPT-4 API 연동 성공
- ✅ 번역 품질 평균 4.0 이상
- ✅ 캐싱 정상 작동
- ✅ 비용 예산 내 운영

---

#### 📌 Task 2.6: Claude 3.5 요약 시스템
**담당**: ML 엔지니어
**기간**: 3일

**세부 작업**:
- [ ] Anthropic SDK 설치
  ```bash
  poetry add anthropic
  ```
- [ ] Claude 요약 함수
  ```python
  # app/services/summarizer.py
  import anthropic

  client = anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)

  async def summarize_text(text: str) -> str:
      message = client.messages.create(
          model="claude-3-5-sonnet-20241022",
          max_tokens=200,
          messages=[
              {
                  "role": "user",
                  "content": f"다음 글을 3줄로 요약해주세요:\n{text}"
              }
          ]
      )
      return message.content[0].text
  ```
- [ ] 3줄 요약 품질 검증
  - 핵심 정보 포함 여부
  - 간결성 (200자 이내)
  - 이해하기 쉬운 문장

**완료 기준**:
- ✅ Claude API 연동 성공
- ✅ 3줄 요약 품질 검증 통과
- ✅ 처리 속도 <2초

---

#### 📌 Task 2.7: 감정 분석 시스템
**담당**: ML 엔지니어
**기간**: 3일

**세부 작업**:
- [ ] FinBERT 모델 설치
  ```bash
  poetry add transformers torch
  ```
- [ ] 감정 분석 함수
  ```python
  # app/services/sentiment.py
  from transformers import AutoModelForSequenceClassification, AutoTokenizer

  model = AutoModelForSequenceClassification.from_pretrained("ProsusAI/finbert")
  tokenizer = AutoTokenizer.from_pretrained("ProsusAI/finbert")

  def analyze_sentiment(text: str):
      inputs = tokenizer(text, return_tensors="pt", truncation=True)
      outputs = model(**inputs)
      probabilities = torch.nn.functional.softmax(outputs.logits, dim=-1)

      sentiment = {
          "positive": probabilities[0][0].item(),
          "negative": probabilities[0][1].item(),
          "neutral": probabilities[0][2].item()
      }
      return sentiment
  ```
- [ ] 감정 점수 계산
  - Positive: 긍정 점수
  - Negative: 부정 점수
  - Neutral: 중립 점수
  - 신뢰도 점수 (Confidence)

**완료 기준**:
- ✅ FinBERT 모델 로드 성공
- ✅ 감정 분석 정확도 >80%
- ✅ 처리 속도 <1초

---

### Week 9-11: Frontend UI 개발

#### 📌 Task 2.8: 포트폴리오 선택기 컴포넌트
**담당**: Frontend 개발자
**기간**: 3일

**세부 작업**:
- [ ] `PortfolioSelector.tsx` 개발
  ```tsx
  // components/feed/PortfolioSelector.tsx
  import { Chip } from '@toss/tds-mobile';

  export default function PortfolioSelector() {
    const { portfolio, selectedTickers, toggleTicker } = usePortfolio();

    return (
      <div>
        <h3>내 포트폴리오</h3>
        {portfolio.map(stock => (
          <Chip
            key={stock.ticker}
            onClick={() => toggleTicker(stock.ticker)}
            selected={selectedTickers.includes(stock.ticker)}
          >
            {stock.ticker} {stock.name}
          </Chip>
        ))}
      </div>
    );
  }
  ```
- [ ] Zustand 스토어 설정
  ```typescript
  // store/portfolioStore.ts
  import { create } from 'zustand';

  interface PortfolioStore {
    portfolio: Stock[];
    selectedTickers: string[];
    toggleTicker: (ticker: string) => void;
  }

  export const usePortfolio = create<PortfolioStore>((set) => ({
    portfolio: [],
    selectedTickers: [],
    toggleTicker: (ticker) => set((state) => ({
      selectedTickers: state.selectedTickers.includes(ticker)
        ? state.selectedTickers.filter(t => t !== ticker)
        : [...state.selectedTickers, ticker]
    }))
  }));
  ```
- [ ] TDS Chip 컴포넌트 스타일링
  - 선택/비선택 상태 시각화
  - 다크 모드 대응

**완료 기준**:
- ✅ 포트폴리오 목록 표시
- ✅ 종목 선택/해제 기능 작동
- ✅ TDS 디자인 가이드 준수

---

#### 📌 Task 2.9: 게시물 카드 컴포넌트
**담당**: Frontend 개발자
**기간**: 4일

**세부 작업**:
- [ ] `PostCard.tsx` 개발
  ```tsx
  // components/feed/PostCard.tsx
  import { Card, Badge, Button } from '@toss/tds-mobile';

  export default function PostCard({ post }: { post: Post }) {
    return (
      <Card>
        <Badge variant={post.sentiment === 'positive' ? 'success' : 'error'}>
          {post.source}
        </Badge>
        <h4>{post.title}</h4>
        <p>{post.summary}</p>
        <div>
          <span>👍 {post.upvotes}</span>
          <span>💬 {post.comments}</span>
        </div>
        <Button variant="text" onClick={() => openOriginal(post.url)}>
          원문 보기
        </Button>
      </Card>
    );
  }
  ```
- [ ] Instagram 스타일 카드 디자인
  - 세로 스크롤 최적화
  - 이미지/차트 임베딩
  - 스와이프 제스처
- [ ] 감정 아이콘 표시
  - 🐂 Bullish (긍정)
  - 🐻 Bearish (부정)
  - 😐 Neutral (중립)

**완료 기준**:
- ✅ 카드 컴포넌트 렌더링
- ✅ TDS 디자인 준수
- ✅ 반응형 레이아웃

---

#### 📌 Task 2.10: 심리 차트 컴포넌트
**담당**: Frontend 개발자
**기간**: 3일

**세부 작업**:
- [ ] `SentimentChart.tsx` 개발
  ```tsx
  // components/feed/SentimentChart.tsx
  import { BarChart } from '@toss/tds-mobile';

  export default function SentimentChart({ ticker }: { ticker: string }) {
    const { data } = useSentiment(ticker);

    return (
      <div>
        <h4>{ticker} 커뮤니티 심리</h4>
        <BarChart
          data={[
            { label: 'Bullish', value: data.bullish },
            { label: 'Bearish', value: data.bearish },
            { label: 'Neutral', value: data.neutral }
          ]}
        />
        <p>1주일 추이: {data.trend}</p>
      </div>
    );
  }
  ```
- [ ] React Query 훅 설정
  ```typescript
  // lib/hooks/useSentiment.ts
  export function useSentiment(ticker: string) {
    return useQuery({
      queryKey: ['sentiment', ticker],
      queryFn: () => apiClient.get(`/api/v1/sentiment/${ticker}`),
      staleTime: 5 * 60 * 1000  // 5분
    });
  }
  ```

**완료 기준**:
- ✅ 심리 차트 표시
- ✅ 실시간 데이터 업데이트
- ✅ TDS BarChart 적용

---

#### 📌 Task 2.11: 피드 목록 페이지
**담당**: Frontend 개발자
**기간**: 3일

**세부 작업**:
- [ ] 메인 페이지 레이아웃
  ```tsx
  // app/page.tsx
  export default function HomePage() {
    return (
      <>
        <Header />
        <PortfolioSelector />
        <PostList />
      </>
    );
  }
  ```
- [ ] 무한 스크롤 구현
  ```typescript
  import { useInfiniteQuery } from '@tanstack/react-query';

  function useInfiniteFeed(tickers: string[]) {
    return useInfiniteQuery({
      queryKey: ['feed', tickers],
      queryFn: ({ pageParam = 0 }) =>
        apiClient.get('/api/v1/feed', {
          tickers: tickers.join(','),
          offset: pageParam,
          limit: 20
        }),
      getNextPageParam: (lastPage, pages) =>
        lastPage.hasMore ? pages.length * 20 : undefined
    });
  }
  ```
- [ ] 로딩 상태 및 Empty State
  ```tsx
  {isLoading && <Skeleton count={5} />}
  {posts.length === 0 && <EmptyState />}
  ```

**완료 기준**:
- ✅ 피드 목록 표시
- ✅ 무한 스크롤 작동
- ✅ 로딩/에러 상태 처리

---

## Phase 3: 베타 테스트 (4주)

### Week 12-13: 베타 유저 리크루팅 및 초기 테스트

#### 📌 Task 3.1: 베타 테스트 준비
**담당**: 프로젝트 매니저 + 마케팅
**기간**: 1주

**세부 작업**:
- [ ] 베타 유저 모집 페이지 제작
  - 구글 폼으로 신청 양식
  - 선정 기준: 토스증권 사용자, 해외주식 월 거래액 상위 10%
  - 혜택: 6개월 무료 프로 플랜
- [ ] 베타 유저 500명 모집
  - 토스 커뮤니티 게시판 공지
  - 주식 관련 온라인 커뮤니티 홍보
  - 인플루언서 협업 (유튜버 리뷰)
- [ ] 피드백 수집 시스템 구축
  - Typeform 설문 양식
  - 인앱 피드백 버튼
  - Slack/Discord 베타 유저 채널

**완료 기준**:
- ✅ 베타 유저 500명 모집 완료
- ✅ 피드백 수집 시스템 가동
- ✅ 베타 테스트 가이드 공유

---

#### 📌 Task 3.2: MVP 배포 및 모니터링
**담당**: DevOps + Backend
**기간**: 3일

**세부 작업**:
- [ ] AWS 프로덕션 환경 구축
  - ECS Fargate 클러스터 생성
  - RDS PostgreSQL (Production)
  - ElastiCache Redis (Production)
  - CloudFront CDN 설정
- [ ] 배포 파이프라인 설정
  - GitHub Actions CI/CD
  - 자동 빌드 및 테스트
  - ECS 자동 배포
- [ ] 모니터링 설정
  - CloudWatch 대시보드
  - 에러 알림 (Slack)
  - 성능 메트릭 (응답 시간, 처리량)
- [ ] 로그 수집 시스템
  - CloudWatch Logs
  - 구조화된 로그 포맷
  - 검색 및 필터링

**완료 기준**:
- ✅ 프로덕션 환경 배포 완료
- ✅ 모니터링 대시보드 가동
- ✅ CI/CD 파이프라인 자동화

---

#### 📌 Task 3.3: 베타 테스트 실행
**담당**: 전체 팀
**기간**: 2주

**세부 작업**:
- [ ] 1주차: 기능 테스트
  - 포트폴리오 동기화 정상 작동 확인
  - 피드 로딩 속도 측정 (<2초 목표)
  - 번역 품질 평가 (사용자 평점)
  - AI 요약 정확도 평가
- [ ] 2주차: 사용성 테스트
  - UX 피드백 수집 (Typeform)
  - 버그 리포트 수집 및 수정
  - 성능 이슈 식별 및 최적화
  - A/B 테스트 (무료 기능 범위)
- [ ] 주간 미팅
  - 매주 금요일 베타 유저와 Q&A
  - 피드백 정리 및 우선순위 결정
  - 다음 주 개선 사항 계획

**완료 기준**:
- ✅ 베타 유저 500명 중 200명 활성 사용
- ✅ 7일 리텐션 40% 이상
- ✅ NPS 점수 +40 이상
- ✅ 주요 버그 0건

---

### Week 14-15: 피드백 반영 및 개선

#### 📌 Task 3.4: 번역 품질 개선
**담당**: ML 엔지니어
**기간**: 1주

**세부 작업**:
- [ ] 번역 오류 사례 수집
  - 사용자 신고 번역 오류 100건 분석
  - 오류 패턴 분류 (금융 용어, 문맥 이해 등)
- [ ] GPT-4 프롬프트 개선
  ```python
  # 개선 전
  "Translate to Korean: {text}"

  # 개선 후
  "금융 전문 번역가로서 다음 주식 투자 관련 글을 자연스러운 한국어로 번역해주세요.
  전문 용어는 일반인도 이해할 수 있게 쉽게 풀어서 설명하세요.
  {text}"
  ```
- [ ] 번역 품질 재평가
  - 개선 후 샘플 100개 재번역
  - 사용자 만족도 조사
  - 목표: 평균 4.5/5.0 이상

**완료 기준**:
- ✅ 번역 오류율 <5%
- ✅ 사용자 만족도 4.5/5.0 이상

---

#### 📌 Task 3.5: UI/UX 개선
**담당**: Frontend + 디자이너
**기간**: 1주

**세부 작업**:
- [ ] 피드백 기반 UI 개선
  - 포트폴리오 선택기 위치 조정
  - 카드 간격 조정
  - 폰트 크기 최적화
- [ ] 다크 모드 품질 개선
  - 색상 대비 재검토
  - 야간 가독성 테스트
- [ ] 로딩 속도 최적화
  - 이미지 lazy loading
  - 코드 스플리팅
  - 캐싱 전략 개선
- [ ] 접근성 개선
  - 스크린 리더 지원
  - 키보드 네비게이션
  - 색맹 모드 지원

**완료 기준**:
- ✅ Lighthouse 점수 90 이상
- ✅ 로딩 속도 <2초
- ✅ WCAG 2.1 AA 준수

---

#### 📌 Task 3.6: 성능 최적화
**담당**: Backend + DevOps
**기간**: 1주

**세부 작업**:
- [ ] 데이터베이스 쿼리 최적화
  - 인덱스 추가 (ticker, published_at)
  - 쿼리 실행 계획 분석
  - N+1 쿼리 제거
- [ ] 캐싱 전략 강화
  - Redis 캐시 히트율 >80%
  - 자주 조회되는 데이터 선 캐싱
  - TTL 최적화
- [ ] API 응답 시간 단축
  - 비동기 처리 확대
  - 배치 처리 최적화
  - CDN 활용 확대
- [ ] 서버 리소스 최적화
  - ECS Task 크기 조정
  - Auto Scaling 정책 조정
  - 비용 최적화

**완료 기준**:
- ✅ API 응답 시간 P95 <1초
- ✅ 캐시 히트율 >80%
- ✅ 서버 비용 20% 절감

---

## Phase 4: 정식 출시 준비 (2주)

### Week 16-17: 앱인토스 심사 준비 및 제출

#### 📌 Task 4.1: 앱인토스 정책 준수 검증
**담당**: 프로젝트 매니저 + 개발팀
**기간**: 3일

**세부 작업**:
- [ ] 체크리스트 검증
  ```
  ✅ 1. iframe 사용 금지
  ✅ 2. 완결적 서비스 (외부 링크 최소화)
  ✅ 3. 금융상품 판매 금지 (투자 조언 없음)
  ✅ 4. 유료 교육 금지 (커뮤니티 번역만)
  ✅ 5. 사행성 금지
  ✅ 6. 무료 진입 가능 (무료 플랜 제공)
  ✅ 7. 브랜드 로고 600x600px 정방형
  ✅ 8. 브랜드 이름 한글 사용
  ✅ 9. 모든 텍스트 "해요체" 사용
  ✅ 10. 능동형 문장 사용
  ```
- [ ] 면책 문구 추가
  ```
  "본 서비스는 커뮤니티 의견을 번역/요약하며,
  투자 조언이 아닙니다. 투자 책임은 본인에게 있습니다."
  ```
- [ ] 개인정보 처리방침 작성
  - 토스증권 포트폴리오 데이터 처리
  - 제3자 공유 금지 명시
  - GDPR/PIPA 준수
- [ ] 이용약관 작성
  - 서비스 이용 규칙
  - 금지 행위 명시
  - 환불 정책

**완료 기준**:
- ✅ 모든 정책 준수 항목 통과
- ✅ 법무 검토 완료
- ✅ 이용약관 및 개인정보 처리방침 게시

---

#### 📌 Task 4.2: 브랜딩 및 마케팅 자료 준비
**담당**: 디자이너 + 마케팅
**기간**: 3일

**세부 작업**:
- [ ] 정식 브랜드 로고 제작
  - 600×600px 정방형 PNG
  - 라이트/다크 모드 대응
  - 앱인토스 가이드 준수
- [ ] 앱 스크린샷 준비
  - 메인 피드 화면
  - 포트폴리오 선택 화면
  - 심리 차트 화면
  - 게시물 상세 화면
- [ ] 앱 설명 작성
  ```
  제목: 글로벌 주식 커뮤니티

  부제: Reddit, Twitter 해외 투자자 토론을 한글로

  설명:
  해외 주식 투자자들의 실시간 토론을 AI가 한글로 번역해요.
  내 보유 종목 중심으로 자동 큐레이션되는 커뮤니티 피드!

  • Reddit r/wallstreetbets, r/stocks 실시간 번역
  • Twitter 주요 트레이더 의견 요약
  • 투자자 심리 지수 한눈에 확인
  • 토스증권 보유 종목 자동 연동
  ```
- [ ] 홍보 영상 제작 (30초)
  - 앱 사용 시연
  - 핵심 기능 소개
  - CTA: "지금 무료로 시작"

**완료 기준**:
- ✅ 브랜드 로고 최종 승인
- ✅ 스크린샷 10장 준비
- ✅ 앱 설명 검토 완료
- ✅ 홍보 영상 제작 완료

---

#### 📌 Task 4.3: 최종 테스트 및 버그 수정
**담당**: QA + 개발팀
**기간**: 3일

**세부 작업**:
- [ ] 기능 테스트
  - 모든 주요 기능 수동 테스트
  - Edge Case 테스트
  - 에러 케이스 테스트
- [ ] 성능 테스트
  - 동시 접속 1,000명 부하 테스트
  - API 응답 시간 측정
  - 메모리 누수 검사
- [ ] 보안 테스트
  - mTLS 인증 검증
  - API 키 암호화 확인
  - SQL Injection 방어 확인
  - XSS 방어 확인
- [ ] 크리티컬 버그 수정
  - 우선순위 1 버그 모두 수정
  - 우선순위 2 버그 80% 수정

**완료 기준**:
- ✅ 크리티컬 버그 0건
- ✅ 성능 테스트 통과
- ✅ 보안 테스트 통과

---

#### 📌 Task 4.4: 앱인토스 심사 제출
**담당**: 프로젝트 매니저
**기간**: 1일 (심사 대기 3-5 영업일)

**세부 작업**:
- [ ] 앱인토스 콘솔에서 심사 신청
  - 앱 정보 입력
  - 스크린샷 업로드
  - 앱 설명 입력
  - 이용약관/개인정보처리방침 링크
- [ ] 심사 자료 준비
  - 테스트 계정 제공
  - 기능 설명 문서
  - 정책 준수 증빙 자료
- [ ] 심사 피드백 대응 준비
  - 심사 중 요청사항 즉시 대응
  - 수정 사항 빠르게 반영

**완료 기준**:
- ✅ 심사 신청 완료
- ✅ 심사 통과 (승인)

---

#### 📌 Task 4.5: 런칭 마케팅 준비
**담당**: 마케팅팀
**기간**: 3일

**세부 작업**:
- [ ] 런칭 공지 작성
  - 토스 앱 내 배너
  - 토스증권 크로스 프로모션
  - 이메일 뉴스레터
- [ ] 온라인 커뮤니티 홍보
  - 네이버 카페 (해외주식 갤러리)
  - 디시인사이드 주식 갤러리
  - Reddit r/hanguk
- [ ] 인플루언서 협업
  - 유튜버 10명 리뷰 요청
  - CPA 방식 (가입 1건당 ₩3,000)
- [ ] PR 자료 배포
  - 보도자료 작성
  - 언론사 배포 (테크크런치, 벤처스퀘어)

**완료 기준**:
- ✅ 런칭 공지 준비 완료
- ✅ 인플루언서 10명 확보
- ✅ PR 자료 언론사 배포

---

## Phase 5: 런칭 및 모니터링 (1주)

### Week 18: 정식 출시 및 초기 운영

#### 📌 Task 5.1: 소프트 런칭
**담당**: 전체 팀
**기간**: 2일

**세부 작업**:
- [ ] D-Day 12시 정식 오픈
  - 앱인토스 메인 노출 확인
  - 토스 앱 내 배너 게시
  - 토스증권 크로스 프로모션 시작
- [ ] 실시간 모니터링
  - CloudWatch 대시보드 상시 모니터링
  - 에러 알림 Slack 확인
  - 서버 부하 모니터링
- [ ] 고객 지원 준비
  - 고객센터 채널 오픈 (이메일, 챗봇)
  - FAQ 문서 게시
  - 빠른 응답 체계 (24시간 이내)
- [ ] 초기 유저 피드백 수집
  - 인앱 피드백 버튼
  - 앱 평점 및 리뷰 모니터링
  - 버그 리포트 즉시 대응

**완료 기준**:
- ✅ 정식 오픈 성공
- ✅ 초기 24시간 크리티컬 이슈 0건
- ✅ 첫날 가입자 1,000명 이상

---

#### 📌 Task 5.2: 성과 분석 및 개선 계획
**담당**: 프로젝트 매니저 + 데이터 분석가
**기간**: 3일

**세부 작업**:
- [ ] 첫 주 KPI 분석
  ```
  목표 vs 실제:
  - DAU: 목표 3,000 vs 실제 ?
  - MAU: 목표 10,000 vs 실제 ?
  - 7일 리텐션: 목표 40% vs 실제 ?
  - NPS: 목표 +40 vs 실제 ?
  ```
- [ ] 사용자 행동 분석
  - 가장 많이 본 종목 Top 10
  - 평균 세션 시간
  - 포트폴리오 동기화율
  - 프리미엄 전환율
- [ ] 기술 지표 분석
  - API 응답 시간 P95
  - 에러율 (%)
  - 서버 CPU/메모리 사용률
  - 비용 분석 (AWS, OpenAI, Claude)
- [ ] 개선 우선순위 결정
  - 사용자 피드백 기반 로드맵 조정
  - 다음 분기 계획 수립

**완료 기준**:
- ✅ 첫 주 성과 보고서 작성
- ✅ 개선 우선순위 Top 10 선정
- ✅ 다음 분기 로드맵 수립

---

#### 📌 Task 5.3: 지속적 개선 및 확장 계획
**담당**: 전체 팀
**기간**: 2일

**세부 작업**:
- [ ] 단기 개선 (1개월)
  - 번역 품질 지속 개선
  - UI/UX 개선 (피드백 기반)
  - 성능 최적화
  - 버그 수정
- [ ] 중기 계획 (3개월)
  - 프리미엄 기능 추가
    - 실시간 알림 (급등 감지)
    - AI 인사이트 리포트 (주간)
    - 무제한 조회
  - 구독 모델 최적화
  - 제휴 수수료 협상 (토스증권)
- [ ] 장기 비전 (6-12개월)
  - 국내 주식 뉴스 추가
  - 코인 커뮤니티 추가
  - 자체 커뮤니티 구축
  - 글로벌 확장 (일본, 대만)

**완료 기준**:
- ✅ 단기/중기/장기 로드맵 문서화
- ✅ 팀 전체 공유 및 합의
- ✅ 다음 스프린트 계획 수립

---

## 리소스 계획

### 팀 구성

| 역할 | 인원 | 주요 책임 |
|------|------|----------|
| **프로젝트 매니저** | 1명 | 전체 일정 관리, 의사결정, 리스크 관리 |
| **Frontend 개발자** | 1명 | Next.js, TDS Mobile, UI/UX 구현 |
| **Backend 개발자** | 1명 | FastAPI, PostgreSQL, Redis, API 개발 |
| **ML 엔지니어** | 1명 | GPT-4, Claude, FinBERT, AI 파이프라인 |
| **DevOps 엔지니어** | 0.5명 | AWS, CI/CD, 모니터링 (파트타임) |
| **디자이너** | 0.5명 | 브랜딩, UI/UX 디자인 (파트타임) |
| **QA 엔지니어** | 0.5명 | 테스트, 품질 관리 (파트타임) |
| **합계** | **5.5명** | - |

### 예산 계획

#### 개발 비용
```
인건비 (5.5개월):
- Frontend 개발자: ₩12M/월 × 5.5개월 = ₩66M
- Backend 개발자: ₩12M/월 × 5.5개월 = ₩66M
- ML 엔지니어: ₩14M/월 × 5.5개월 = ₩77M
- DevOps (파트타임): ₩6M/월 × 5.5개월 = ₩33M
- 디자이너 (파트타임): ₩5M/월 × 5.5개월 = ₩27.5M
- QA (파트타임): ₩5M/월 × 5.5개월 = ₩27.5M
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
소계: ₩297M
```

#### 인프라 비용 (5.5개월)
```
AWS:
- ECS Fargate: ₩3M/월 × 5.5 = ₩16.5M
- RDS PostgreSQL: ₩2M/월 × 5.5 = ₩11M
- ElastiCache Redis: ₩1M/월 × 5.5 = ₩5.5M
- S3 + CloudFront: ₩0.5M/월 × 5.5 = ₩2.75M

외부 API:
- Reddit API: ₩0.5M/월 × 5.5 = ₩2.75M
- Twitter API: ₩0.2M/월 × 5.5 = ₩1.1M
- OpenAI GPT-4: ₩6M/월 × 5.5 = ₩33M
- Anthropic Claude: ₩4M/월 × 5.5 = ₩22M
- Stocktwits API: 무료

기타:
- Sentry (모니터링): ₩0.3M/월 × 5.5 = ₩1.65M
- 도메인 + SSL: ₩0.5M
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
소계: ₩96.75M
```

#### 마케팅 비용
```
베타 테스트:
- 베타 유저 혜택 (6개월 무료 프로): 기회비용만
- 베타 리크루팅 광고: ₩3M

정식 출시:
- 온라인 광고: ₩5M
- 인플루언서 협업: ₩10M (CPA ₩3,000 × 3,333명)
- PR 자료 제작: ₩2M
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
소계: ₩20M
```

#### 총 예산
```
개발 인건비: ₩297M
인프라 비용: ₩96.75M
마케팅 비용: ₩20M
예비비 (10%): ₩41.38M
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
총 예산: ₩455.13M ≈ ₩460M
```

**프로젝트 기획서 예산 대비**: ₩85-100M → **실제 필요 예산**: ₩460M (인건비 포함)

---

## 리스크 관리

### 주요 리스크 및 대응 전략

#### 🔴 High Risk

**1. API 비용 폭등**
- **리스크**: GPT-4/Claude API 비용이 예상의 2배 증가
- **확률**: 30%
- **영향**: 수익성 직격 (월 ₩20M → ₩40M)
- **대응**:
  - Plan A: 무료 플랜은 GPT-3.5 사용 (비용 1/10)
  - Plan B: 캐싱 강화로 API 호출 50% 감소
  - Plan C: 자체 번역 모델 파인튜닝 (6개월 후)
- **조기 경보**: 월 API 비용 ₩15M 초과 시 알림

---

**2. 커뮤니티 API 접근 제한**
- **리스크**: Reddit/Twitter API 가격 인상 또는 접근 차단
- **확률**: 20%
- **영향**: 데이터 소스 차단 → 서비스 중단
- **대응**:
  - Plan A: 백업 크롤링 엔진 (Selenium)
  - Plan B: 다중 소스 (Stocktwits 비중 확대)
  - Plan C: 자체 커뮤니티 구축 (장기)
- **조기 경보**: API 응답 에러율 >5% 시 알림

---

**3. 토스증권 파트너십 종료**
- **리스크**: 토스가 자체 커뮤니티 기능 개발 → API 제공 중단
- **확률**: 15%
- **영향**: 핵심 차별화 요소 상실
- **대응**:
  - Plan A: 독점 계약 협상 (1년 이상)
  - Plan B: 다른 증권사 API 준비 (미래에셋, NH)
  - Plan C: 수동 포트폴리오 입력 기능
- **조기 경보**: 토스 측 커뮤니케이션 단절 시

---

#### 🟡 Medium Risk

**4. 경쟁사 모방**
- **리스크**: 네이버/카카오가 3-6개월 내 동일 서비스 출시
- **확률**: 40%
- **영향**: 시장 점유율 위협
- **대응**:
  - Plan A: 선점 효과 (1년 내 100K MAU 확보)
  - Plan B: 토스 독점 파트너십
  - Plan C: AI 번역 품질 차별화 (지속 개선)
- **조기 경보**: 경쟁사 채용 공고 모니터링

---

**5. 법적 규제 강화**
- **리스크**: 금융당국이 "투자 조언" 규제 강화
- **확률**: 25%
- **영향**: 비즈니스 모델 변경 필요
- **대응**:
  - Plan A: 명확한 면책 문구 ("투자 조언 아님")
  - Plan B: 법무 자문 월 1회 검토
  - Plan C: 필요 시 라이선스 취득
- **조기 경보**: 금융당국 정책 변경 공지

---

**6. 베타 테스트 실패**
- **리스크**: 베타 유저 리텐션 <20% (목표 40%)
- **확률**: 30%
- **영향**: PMF 불확실 → 출시 연기
- **대응**:
  - Plan A: 피드백 기반 빠른 개선 (주 1회 배포)
  - Plan B: 베타 기간 연장 (2주 추가)
  - Plan C: 피벗 검토 (커뮤니티 대신 뉴스 중심)
- **조기 경보**: 2주차 리텐션 <30% 시

---

#### 🟢 Low Risk

**7. 기술적 장애**
- **리스크**: 서버 다운, 데이터베이스 장애
- **확률**: 10%
- **영향**: 일시적 서비스 중단
- **대응**:
  - Plan A: AWS Auto Scaling
  - Plan B: 다중 AZ 배포
  - Plan C: 장애 알림 시스템 (PagerDuty)

---

**8. 번역 품질 이슈**
- **리스크**: 사용자 불만 (번역 오류, 이해 불가)
- **확률**: 20%
- **영향**: 사용자 이탈
- **대응**:
  - Plan A: 원문 병행 표시
  - Plan B: 사용자 신고 시스템
  - Plan C: 프롬프트 지속 개선

---

## 성공 지표 (KPI)

### MVP 단계별 목표

#### Phase 3: 베타 테스트 (Week 12-15)
```
사용자 지표:
- ✅ 베타 유저 모집: 500명
- ✅ 활성 사용자: 200명 (40%)
- ✅ 7일 리텐션: 40%
- ✅ NPS: +40 이상

기술 지표:
- ✅ API 응답 시간: <2초 (P95)
- ✅ 가동률: >99%
- ✅ 에러율: <1%

품질 지표:
- ✅ 번역 만족도: 4.0/5.0 이상
- ✅ 요약 정확도: 사용자 평가 4.0/5.0
- ✅ 크리티컬 버그: 0건
```

#### Phase 5: 정식 출시 (Week 18)
```
첫 주 목표:
- ✅ 가입자: 1,000명
- ✅ DAU: 300명 (30%)
- ✅ 앱 평점: 4.5/5.0 이상

첫 달 목표 (Month 1):
- ✅ MAU: 10,000명
- ✅ DAU/MAU: 25%
- ✅ 프리미엄 전환율: 3%
- ✅ MRR: ₩5M

3개월 목표 (Month 3):
- ✅ MAU: 50,000명
- ✅ MRR: ₩30M
- ✅ 30일 리텐션: 30%
- ✅ Churn Rate: <5%/월
```

### 비즈니스 지표

#### 수익
```
베타 단계 (Month 0):
- 매출: ₩0 (무료 제공)
- 비용: ₩20M/월 (인프라 + API)

정식 출시 (Month 1-3):
- MRR: ₩5M → ₩30M (3개월 후)
- ARR 런레이트: ₩360M
- 손익분기: 예상 Month 12
```

#### 성장
```
사용자 성장:
- Month 1: 10K MAU
- Month 3: 50K MAU
- Month 6: 100K MAU
- Month 12: 150K MAU (목표)

수익 성장:
- Month 1: ₩5M MRR
- Month 3: ₩30M MRR
- Month 6: ₩40M MRR
- Month 12: ₩50M MRR (목표)
```

#### 효율성
```
CAC (고객 획득 비용):
- ₩0 (토스 앱 내 무료 유입)

LTV (고객 생애 가치):
- 프리미엄: ₩88,200 (₩4,900 × 18개월)
- 프로: ₩237,600 (₩9,900 × 24개월)

LTV/CAC:
- 무한대 (CAC = 0)

Payback Period:
- 즉시
```

---

## 다음 단계 (Immediate Actions)

### Week 1 (즉시 시작)
1. ✅ 토스 앱인토스 개발자 등록
2. ✅ mTLS 인증서 발급 신청
3. ✅ Reddit/Twitter/OpenAI/Anthropic API 키 발급
4. ✅ AWS 계정 설정 및 기본 인프라 구축
5. ✅ Next.js + FastAPI 프로젝트 초기화
6. ✅ 팀 킥오프 미팅 및 역할 분담

### Week 2-3 (기반 구축)
1. ✅ 프로젝트 구조 설정 (Frontend + Backend)
2. ✅ 토스증권 API 연동
3. ✅ 로깅 및 에러 핸들링 시스템
4. ✅ 데이터베이스 스키마 설계

### Week 4-11 (핵심 기능 개발)
1. ✅ Reddit/Twitter/Stocktwits 데이터 수집
2. ✅ GPT-4 번역 + Claude 요약 + FinBERT 감정 분석
3. ✅ 프론트엔드 UI 개발 (포트폴리오, 피드, 차트)
4. ✅ 무한 스크롤 + 실시간 업데이트

### Week 12-15 (베타 테스트)
1. ✅ 베타 유저 500명 모집
2. ✅ 피드백 수집 및 개선
3. ✅ 성능 최적화

### Week 16-17 (출시 준비)
1. ✅ 앱인토스 정책 준수 검증
2. ✅ 심사 제출 및 통과
3. ✅ 런칭 마케팅 준비

### Week 18 (정식 출시)
1. ✅ D-Day 정식 오픈
2. ✅ 실시간 모니터링
3. ✅ 성과 분석 및 개선 계획

---

**문서 버전**: 1.0
**최종 업데이트**: 2025-10-22
**작성자**: 프로젝트 기획팀
**예상 기간**: 5.5개월 (22주)
**예상 예산**: ₩460M (인건비 포함)

---

## 📝 참고 문서

### 내부 문서
- `해외증권_커뮤니티피드_프로젝트기획서.md` (PRD)
- `해외증권투자자_니즈분석_검증보고서.md` (시장 검증)
- `비즈니스패널_해외증권뉴스피드_분석.md` (전략 검증)
- `프로젝트_재설계_문서.md` (기술 아키텍처)
- `앱인토스_개발팀_가이드.md` (기술 가이드)
- `앱인토스_UIUX팀_가이드.md` (디자인 가이드)

### 외부 링크
- [토스 앱인토스 개발자센터](https://developers-apps-in-toss.toss.im/)
- [TDS Mobile 문서](https://tossmini-docs.toss.im/tds-mobile/)
- [Reddit API 문서](https://www.reddit.com/dev/api/)
- [OpenAI API 문서](https://platform.openai.com/docs)
- [Anthropic API 문서](https://docs.anthropic.com/)
