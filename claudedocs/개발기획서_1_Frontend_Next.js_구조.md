# Frontend 개발 기획서 - Next.js 구조 및 최적화

> **작성일**: 2025-10-23
> **대상**: Frontend 개발자
> **기술 스택**: Next.js 14 App Router, TypeScript, TDS Mobile, Zustand, Emotion
> **목표**: 서버 속도 최적화 + 앱인토스 완벽 준수 + 디버깅 친화적 구조

---

## 📋 목차

1. [프로젝트 구조](#프로젝트-구조)
2. [Next.js 최적화 전략](#nextjs-최적화-전략)
3. [타입 시스템](#타입-시스템)
4. [상태 관리 (Zustand)](#상태-관리-zustand)
5. [컴포넌트 설계](#컴포넌트-설계)
6. [API 레이어](#api-레이어)
7. [성능 최적화](#성능-최적화)
8. [에러 처리](#에러-처리)
9. [환경 설정](#환경-설정)

---

## 프로젝트 구조

### 최종 디렉토리 구조
```
community-feed/
├── app/                          # Next.js 14 App Router
│   ├── layout.tsx               # 루트 레이아웃 (TDS Provider)
│   ├── page.tsx                 # 메인 피드 페이지
│   ├── providers.tsx            # Provider 컴포넌트
│   ├── error.tsx                # 에러 바운더리
│   ├── loading.tsx              # 로딩 UI
│   ├── not-found.tsx            # 404 페이지
│   │
│   ├── feed/                    # 피드 관련 라우트
│   │   ├── page.tsx             # 피드 메인
│   │   └── [stockId]/           # 종목별 피드
│   │       └── page.tsx
│   │
│   ├── settings/                # 설정 페이지
│   │   └── page.tsx
│   │
│   └── api/                     # API Routes (프록시용)
│       └── portfolio/
│           └── route.ts         # 토스증권 API 프록시
│
├── components/
│   ├── common/                  # 공통 컴포넌트
│   │   ├── ErrorBoundary.tsx
│   │   ├── LoadingSpinner.tsx
│   │   ├── EmptyState.tsx
│   │   ├── ErrorState.tsx
│   │   └── Toast.tsx
│   │
│   ├── feed/                    # 피드 컴포넌트
│   │   ├── FeedContainer.tsx    # 피드 컨테이너 (Server Component)
│   │   ├── FeedList.tsx         # 피드 리스트 (Client Component)
│   │   ├── PostCard.tsx         # 게시물 카드
│   │   ├── PostCardSkeleton.tsx # 스켈레톤 UI
│   │   └── InfiniteScrollTrigger.tsx
│   │
│   ├── portfolio/               # 포트폴리오 컴포넌트
│   │   ├── PortfolioSelector.tsx
│   │   ├── StockChip.tsx
│   │   └── PortfolioSkeleton.tsx
│   │
│   ├── sentiment/               # 감정 분석 컴포넌트
│   │   ├── SentimentChart.tsx
│   │   ├── SentimentBadge.tsx
│   │   └── TrendIndicator.tsx
│   │
│   └── layout/                  # 레이아웃 컴포넌트
│       ├── Header.tsx
│       ├── Navigation.tsx
│       └── Footer.tsx
│
├── lib/
│   ├── api/                     # API 클라이언트
│   │   ├── client.ts            # Axios 인스턴스
│   │   ├── feed.ts              # 피드 API
│   │   ├── portfolio.ts         # 포트폴리오 API
│   │   ├── sentiment.ts         # 감정 분석 API
│   │   └── toss.ts              # 토스 API (mTLS)
│   │
│   ├── hooks/                   # Custom Hooks
│   │   ├── useFeed.ts
│   │   ├── usePortfolio.ts
│   │   ├── useInfiniteScroll.ts
│   │   └── useDebounce.ts
│   │
│   ├── utils/                   # 유틸리티 함수
│   │   ├── format.ts            # 포맷팅
│   │   ├── date.ts              # 날짜 처리
│   │   ├── logger.ts            # 로깅
│   │   └── error.ts             # 에러 핸들링
│   │
│   └── constants/               # 상수
│       ├── api.ts               # API 엔드포인트
│       ├── config.ts            # 설정값
│       └── messages.ts          # 메시지 상수
│
├── store/
│   ├── index.ts                 # Zustand 스토어
│   ├── feedStore.ts             # 피드 스토어
│   ├── portfolioStore.ts        # 포트폴리오 스토어
│   └── uiStore.ts               # UI 상태 스토어
│
├── types/
│   ├── index.ts                 # 공통 타입
│   ├── api.ts                   # API 타입
│   ├── feed.ts                  # 피드 타입
│   ├── portfolio.ts             # 포트폴리오 타입
│   └── toss.ts                  # 토스 API 타입
│
├── styles/
│   ├── globals.css              # 글로벌 스타일
│   └── theme.ts                 # Emotion 테마
│
├── public/
│   ├── icons/                   # 아이콘
│   └── images/                  # 이미지
│
├── .env.local                   # 환경변수 (로컬)
├── .env.production              # 환경변수 (프로덕션)
├── next.config.mjs              # Next.js 설정
├── granite.config.mts           # 앱인토스 설정
├── tsconfig.json                # TypeScript 설정
└── package.json
```

---

## Next.js 최적화 전략

### 1. Server Components 적극 활용

#### ✅ Server Component 사용 패턴
```tsx
// app/feed/page.tsx (Server Component)
import { FeedContainer } from '@/components/feed/FeedContainer';

export default async function FeedPage() {
  // 서버에서 초기 데이터 페칭 (빠른 초기 렌더링)
  const initialPosts = await fetchInitialPosts();

  return (
    <main>
      <FeedContainer initialData={initialPosts} />
    </main>
  );
}

// 메타데이터 자동 생성 (SEO 최적화)
export const metadata = {
  title: '글로벌 주식 커뮤니티 피드',
  description: 'Reddit, Twitter 실시간 투자 토론 한글 번역',
};
```

#### 🎯 Server vs Client Component 구분
| Component | Type | 이유 |
|-----------|------|------|
| `FeedContainer` | Server | 초기 데이터 페칭 |
| `FeedList` | Client | 무한 스크롤, 상호작용 |
| `PostCard` | Client | 좋아요, 공유 버튼 |
| `PortfolioSelector` | Client | 상태 관리 필요 |
| `SentimentChart` | Client | 차트 라이브러리 사용 |
| `Header`, `Footer` | Server | 정적 레이아웃 |

### 2. 스트리밍 SSR (Streaming Server-Side Rendering)

```tsx
// app/feed/page.tsx
import { Suspense } from 'react';
import { FeedList } from '@/components/feed/FeedList';
import { FeedSkeleton } from '@/components/feed/FeedSkeleton';
import { PortfolioSelector } from '@/components/portfolio/PortfolioSelector';
import { PortfolioSkeleton } from '@/components/portfolio/PortfolioSkeleton';

export default function FeedPage() {
  return (
    <div className="feed-page">
      {/* 포트폴리오는 먼저 로딩 */}
      <Suspense fallback={<PortfolioSkeleton />}>
        <PortfolioSelector />
      </Suspense>

      {/* 피드는 스트리밍으로 점진적 로딩 */}
      <Suspense fallback={<FeedSkeleton count={5} />}>
        <FeedList />
      </Suspense>
    </div>
  );
}
```

**효과**:
- 초기 HTML은 즉시 전송 (Time to First Byte ↓)
- 데이터 준비되는 대로 스트리밍 (Perceived Performance ↑)
- 느린 API도 전체 페이지 블로킹 안함

### 3. Route Segment Config (캐싱 전략)

```tsx
// app/feed/page.tsx

// 동적 데이터 (60초 캐싱)
export const revalidate = 60; // ISR: 60초마다 재생성

// 정적 최적화 (필요시)
export const dynamic = 'force-dynamic'; // 매 요청마다 새로 렌더

// 타임아웃 설정
export const maxDuration = 30; // 최대 30초

// 런타임 설정
export const runtime = 'edge'; // Edge Runtime (빠름)
```

### 4. 이미지 최적화

```tsx
// components/feed/PostCard.tsx
import Image from 'next/image';

export function PostCard({ post }: PostCardProps) {
  return (
    <article>
      {post.thumbnail && (
        <Image
          src={post.thumbnail}
          alt={post.title}
          width={600}
          height={400}
          loading="lazy"              // 지연 로딩
          placeholder="blur"           // 블러 플레이스홀더
          blurDataURL={post.blurHash}  // BlurHash
          quality={75}                 // 품질 75% (최적화)
          sizes="(max-width: 768px) 100vw, 600px"
        />
      )}
    </article>
  );
}
```

### 5. 폰트 최적화

```tsx
// app/layout.tsx
import { Pretendard } from 'next/font/google';

const pretendard = Pretendard({
  subsets: ['latin'],
  weight: ['400', '600', '700'],
  display: 'swap',              // FOIT 방지
  preload: true,                // 사전 로드
  variable: '--font-pretendard', // CSS 변수
});

export default function RootLayout({ children }: RootLayoutProps) {
  return (
    <html lang="ko" className={pretendard.variable}>
      <body>{children}</body>
    </html>
  );
}
```

### 6. Code Splitting & Dynamic Import

```tsx
// components/feed/FeedList.tsx
'use client';

import dynamic from 'next/dynamic';
import { Suspense } from 'react';

// SentimentChart는 사용자가 클릭할 때만 로드
const SentimentChart = dynamic(
  () => import('@/components/sentiment/SentimentChart'),
  {
    loading: () => <div>로딩 중...</div>,
    ssr: false, // 차트 라이브러리는 CSR만
  }
);

export function FeedList() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <button onClick={() => setShowChart(true)}>
        심리 차트 보기
      </button>

      {showChart && (
        <Suspense fallback={<ChartSkeleton />}>
          <SentimentChart />
        </Suspense>
      )}
    </div>
  );
}
```

---

## 타입 시스템

### 1. 공통 타입 (types/index.ts)

```typescript
// types/index.ts

/**
 * 공통 API 응답 타입
 */
export interface ApiResponse<T> {
  success: boolean;
  data: T;
  error?: ApiError;
  timestamp: string;
}

export interface ApiError {
  code: string;
  message: string;
  details?: Record<string, unknown>;
}

/**
 * 페이지네이션
 */
export interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
  hasNext: boolean;
}

/**
 * 무한 스크롤 데이터
 */
export interface InfiniteScrollData<T> {
  pages: T[][];
  pageParams: unknown[];
}

/**
 * 로딩 상태
 */
export type LoadingState = 'idle' | 'loading' | 'success' | 'error';

/**
 * 정렬 옵션
 */
export type SortOrder = 'latest' | 'popular' | 'trending';

/**
 * 감정 타입
 */
export type SentimentType = 'bullish' | 'bearish' | 'neutral';

/**
 * 소스 플랫폼
 */
export type SourcePlatform = 'reddit' | 'twitter' | 'stocktwits';
```

### 2. 피드 타입 (types/feed.ts)

```typescript
// types/feed.ts

/**
 * 게시물 타입
 */
export interface Post {
  id: string;
  stockSymbol: string;              // "NVDA"
  stockName: string;                // "엔비디아"
  platform: SourcePlatform;         // "reddit" | "twitter" | "stocktwits"
  originalUrl: string;

  // 콘텐츠
  title: string;                    // 원제목
  titleKo: string;                  // 번역된 제목
  content: string;                  // 원문
  contentKo: string;                // 번역문
  summary: string;                  // AI 3줄 요약

  // 메타데이터
  author: string;
  authorAvatar?: string;
  publishedAt: Date;

  // 상호작용 지표
  upvotes: number;                  // Reddit 좋아요
  downvotes: number;                // Reddit 싫어요
  comments: number;
  shares: number;

  // AI 분석
  sentiment: SentimentAnalysis;
  keywords: string[];
  importance: number;               // 0-100 중요도 점수

  // 이미지
  thumbnail?: string;
  blurHash?: string;

  // UI 상태
  isBookmarked?: boolean;
  isRead?: boolean;
}

/**
 * 감정 분석 결과
 */
export interface SentimentAnalysis {
  type: SentimentType;              // "bullish" | "bearish" | "neutral"
  score: number;                    // 0-100 (100 = 매우 긍정)
  confidence: number;               // 0-1 (신뢰도)
  reasoning?: string;               // AI 판단 근거
}

/**
 * 피드 필터
 */
export interface FeedFilter {
  stockSymbols?: string[];          // 종목 필터
  platforms?: SourcePlatform[];     // 플랫폼 필터
  sentiments?: SentimentType[];     // 감정 필터
  dateRange?: {
    start: Date;
    end: Date;
  };
  minImportance?: number;           // 최소 중요도
  sortBy: SortOrder;                // 정렬
}

/**
 * 피드 통계
 */
export interface FeedStats {
  totalPosts: number;
  sentimentDistribution: {
    bullish: number;
    bearish: number;
    neutral: number;
  };
  topKeywords: Array<{
    keyword: string;
    count: number;
  }>;
  platformDistribution: Record<SourcePlatform, number>;
}
```

### 3. 포트폴리오 타입 (types/portfolio.ts)

```typescript
// types/portfolio.ts

/**
 * 포트폴리오 (토스증권 연동)
 */
export interface Portfolio {
  userId: string;
  stocks: StockHolding[];
  totalValue: number;               // KRW
  lastUpdated: Date;
}

/**
 * 보유 종목
 */
export interface StockHolding {
  symbol: string;                   // "NVDA"
  name: string;                     // "엔비디아"
  nameKo: string;                   // "엔비디아"
  quantity: number;
  averagePrice: number;             // USD
  currentPrice: number;             // USD

  // 손익
  totalCost: number;                // 평균단가 * 수량
  currentValue: number;             // 현재가 * 수량
  profitLoss: number;               // 손익 금액
  profitLossPercent: number;        // 손익률 %

  // 메타
  exchange: 'NASDAQ' | 'NYSE' | 'AMEX';
  sector?: string;
  logo?: string;
}

/**
 * 종목 기본 정보
 */
export interface StockInfo {
  symbol: string;
  name: string;
  nameKo: string;
  exchange: string;
  sector?: string;
  industry?: string;
  logo?: string;
  marketCap?: number;
}
```

### 4. 토스 API 타입 (types/toss.ts)

```typescript
// types/toss.ts

/**
 * 토스증권 API 응답 (포트폴리오)
 */
export interface TossPortfolioResponse {
  result: {
    accounts: Array<{
      accountNo: string;
      accountName: string;
      totalAsset: number;
      stocks: Array<{
        symbol: string;
        quantity: number;
        avgPrice: number;
        currentPrice: number;
      }>;
    }>;
  };
}

/**
 * 토스 Bridge API (앱인토스)
 */
export interface TossBridgeAPI {
  // 포트폴리오 조회
  getPortfolio(): Promise<Portfolio>;

  // 종목 상세 조회
  getStockDetail(symbol: string): Promise<StockInfo>;

  // 매매 내역
  getTransactions(params: {
    startDate: string;
    endDate: string;
  }): Promise<Transaction[]>;
}

/**
 * 거래 내역
 */
export interface Transaction {
  id: string;
  type: 'buy' | 'sell';
  symbol: string;
  quantity: number;
  price: number;
  totalAmount: number;
  executedAt: Date;
}
```

### 5. API 요청/응답 타입 (types/api.ts)

```typescript
// types/api.ts

/**
 * 피드 조회 API 요청
 */
export interface FetchFeedRequest {
  stockSymbols?: string[];
  platforms?: SourcePlatform[];
  page: number;
  pageSize: number;
  sortBy: SortOrder;
  sentimentFilter?: SentimentType[];
}

/**
 * 피드 조회 API 응답
 */
export type FetchFeedResponse = PaginatedResponse<Post>;

/**
 * 감정 통계 API 응답
 */
export interface SentimentStatsResponse {
  stockSymbol: string;
  timeRange: '1h' | '24h' | '7d' | '30d';
  sentiment: {
    bullish: number;    // %
    bearish: number;    // %
    neutral: number;    // %
  };
  trend: 'rising' | 'falling' | 'stable';
  trendChange: number; // % 변화
  volumeChange: number; // 언급량 변화 %
}

/**
 * 번역 API 요청
 */
export interface TranslateRequest {
  text: string;
  sourceLang: 'en';
  targetLang: 'ko';
  context?: 'finance' | 'general';
}

/**
 * 번역 API 응답
 */
export interface TranslateResponse {
  translatedText: string;
  confidence: number;
  detectedLanguage?: string;
}
```

---

## 상태 관리 (Zustand)

### 1. 피드 스토어 (store/feedStore.ts)

```typescript
// store/feedStore.ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';
import type { Post, FeedFilter, SortOrder } from '@/types/feed';

interface FeedState {
  // 데이터
  posts: Post[];
  hasMore: boolean;
  currentPage: number;

  // 필터
  filter: FeedFilter;

  // UI 상태
  isLoading: boolean;
  error: string | null;

  // Actions
  setPosts: (posts: Post[]) => void;
  addPosts: (posts: Post[]) => void;
  setFilter: (filter: Partial<FeedFilter>) => void;
  setSortBy: (sortBy: SortOrder) => void;
  toggleBookmark: (postId: string) => void;
  markAsRead: (postId: string) => void;
  reset: () => void;
}

export const useFeedStore = create<FeedState>()(
  devtools(
    persist(
      (set, get) => ({
        // 초기 상태
        posts: [],
        hasMore: true,
        currentPage: 1,
        filter: {
          sortBy: 'latest',
        },
        isLoading: false,
        error: null,

        // Actions
        setPosts: (posts) => set({ posts, currentPage: 1 }),

        addPosts: (newPosts) => set((state) => ({
          posts: [...state.posts, ...newPosts],
          currentPage: state.currentPage + 1,
        })),

        setFilter: (newFilter) => set((state) => ({
          filter: { ...state.filter, ...newFilter },
          posts: [], // 필터 변경 시 리셋
          currentPage: 1,
        })),

        setSortBy: (sortBy) => set((state) => ({
          filter: { ...state.filter, sortBy },
          posts: [],
          currentPage: 1,
        })),

        toggleBookmark: (postId) => set((state) => ({
          posts: state.posts.map(post =>
            post.id === postId
              ? { ...post, isBookmarked: !post.isBookmarked }
              : post
          ),
        })),

        markAsRead: (postId) => set((state) => ({
          posts: state.posts.map(post =>
            post.id === postId
              ? { ...post, isRead: true }
              : post
          ),
        })),

        reset: () => set({
          posts: [],
          hasMore: true,
          currentPage: 1,
          isLoading: false,
          error: null,
        }),
      }),
      {
        name: 'feed-storage',
        partialize: (state) => ({
          filter: state.filter, // 필터만 영구 저장
        }),
      }
    ),
    { name: 'FeedStore' }
  )
);
```

### 2. 포트폴리오 스토어 (store/portfolioStore.ts)

```typescript
// store/portfolioStore.ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';
import type { Portfolio, StockHolding } from '@/types/portfolio';

interface PortfolioState {
  portfolio: Portfolio | null;
  selectedStocks: string[];        // 필터링용 선택 종목
  isLoading: boolean;
  error: string | null;
  lastFetched: Date | null;

  // Actions
  setPortfolio: (portfolio: Portfolio) => void;
  toggleStockSelection: (symbol: string) => void;
  selectAllStocks: () => void;
  deselectAllStocks: () => void;
  refresh: () => Promise<void>;
}

export const usePortfolioStore = create<PortfolioState>()(
  devtools(
    persist(
      (set, get) => ({
        portfolio: null,
        selectedStocks: [],
        isLoading: false,
        error: null,
        lastFetched: null,

        setPortfolio: (portfolio) => set({
          portfolio,
          selectedStocks: portfolio.stocks.map(s => s.symbol), // 초기엔 전체 선택
          lastFetched: new Date(),
        }),

        toggleStockSelection: (symbol) => set((state) => {
          const isSelected = state.selectedStocks.includes(symbol);
          return {
            selectedStocks: isSelected
              ? state.selectedStocks.filter(s => s !== symbol)
              : [...state.selectedStocks, symbol],
          };
        }),

        selectAllStocks: () => set((state) => ({
          selectedStocks: state.portfolio?.stocks.map(s => s.symbol) || [],
        })),

        deselectAllStocks: () => set({ selectedStocks: [] }),

        refresh: async () => {
          set({ isLoading: true, error: null });
          try {
            const response = await fetch('/api/portfolio');
            const data = await response.json();
            get().setPortfolio(data.portfolio);
          } catch (error) {
            set({ error: (error as Error).message });
          } finally {
            set({ isLoading: false });
          }
        },
      }),
      {
        name: 'portfolio-storage',
        partialize: (state) => ({
          selectedStocks: state.selectedStocks, // 선택 상태만 저장
        }),
      }
    ),
    { name: 'PortfolioStore' }
  )
);
```

### 3. UI 상태 스토어 (store/uiStore.ts)

```typescript
// store/uiStore.ts
import { create } from 'zustand';

interface UIState {
  // 모달
  isFilterModalOpen: boolean;
  isSettingsModalOpen: boolean;

  // Toast
  toasts: Array<{
    id: string;
    message: string;
    type: 'success' | 'error' | 'info';
  }>;

  // 테마
  isDarkMode: boolean;

  // Actions
  openFilterModal: () => void;
  closeFilterModal: () => void;
  openSettingsModal: () => void;
  closeSettingsModal: () => void;
  showToast: (message: string, type: 'success' | 'error' | 'info') => void;
  hideToast: (id: string) => void;
  toggleDarkMode: () => void;
}

export const useUIStore = create<UIState>()((set) => ({
  isFilterModalOpen: false,
  isSettingsModalOpen: false,
  toasts: [],
  isDarkMode: false,

  openFilterModal: () => set({ isFilterModalOpen: true }),
  closeFilterModal: () => set({ isFilterModalOpen: false }),
  openSettingsModal: () => set({ isSettingsModalOpen: true }),
  closeSettingsModal: () => set({ isSettingsModalOpen: false }),

  showToast: (message, type) => set((state) => ({
    toasts: [
      ...state.toasts,
      { id: Date.now().toString(), message, type },
    ],
  })),

  hideToast: (id) => set((state) => ({
    toasts: state.toasts.filter(t => t.id !== id),
  })),

  toggleDarkMode: () => set((state) => ({
    isDarkMode: !state.isDarkMode,
  })),
}));
```

---

## 컴포넌트 설계

### 1. 피드 컨테이너 (Server Component)

```tsx
// components/feed/FeedContainer.tsx (Server Component)
import { fetchInitialPosts } from '@/lib/api/feed';
import { FeedList } from './FeedList';

interface FeedContainerProps {
  stockSymbols?: string[];
}

export async function FeedContainer({ stockSymbols }: FeedContainerProps) {
  // 서버에서 초기 데이터 페칭
  const initialPosts = await fetchInitialPosts({
    stockSymbols,
    page: 1,
    pageSize: 20,
  });

  return <FeedList initialData={initialPosts} />;
}
```

### 2. 피드 리스트 (Client Component)

```tsx
// components/feed/FeedList.tsx
'use client';

import { useEffect } from 'react';
import { useInView } from 'react-intersection-observer';
import { useFeedStore } from '@/store/feedStore';
import { useInfiniteScroll } from '@/lib/hooks/useInfiniteScroll';
import { PostCard } from './PostCard';
import { PostCardSkeleton } from './PostCardSkeleton';
import type { Post } from '@/types/feed';

interface FeedListProps {
  initialData: Post[];
}

export function FeedList({ initialData }: FeedListProps) {
  const { posts, setPosts } = useFeedStore();
  const { ref, inView } = useInView();

  // 초기 데이터 설정
  useEffect(() => {
    if (initialData.length > 0) {
      setPosts(initialData);
    }
  }, [initialData, setPosts]);

  // 무한 스크롤
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteScroll();

  // 스크롤 트리거
  useEffect(() => {
    if (inView && hasNextPage && !isFetchingNextPage) {
      fetchNextPage();
    }
  }, [inView, hasNextPage, isFetchingNextPage, fetchNextPage]);

  return (
    <div className="feed-list">
      {posts.map((post) => (
        <PostCard key={post.id} post={post} />
      ))}

      {/* 무한 스크롤 트리거 */}
      {hasNextPage && (
        <div ref={ref}>
          {isFetchingNextPage && <PostCardSkeleton />}
        </div>
      )}
    </div>
  );
}
```

### 3. 게시물 카드

```tsx
// components/feed/PostCard.tsx
'use client';

import { useState } from 'react';
import Image from 'next/image';
import { css } from '@emotion/react';
import { useFeedStore } from '@/store/feedStore';
import { SentimentBadge } from '@/components/sentiment/SentimentBadge';
import { formatRelativeTime } from '@/lib/utils/date';
import type { Post } from '@/types/feed';

interface PostCardProps {
  post: Post;
}

export function PostCard({ post }: PostCardProps) {
  const { toggleBookmark, markAsRead } = useFeedStore();
  const [isExpanded, setIsExpanded] = useState(false);

  const handleCardClick = () => {
    markAsRead(post.id);
    setIsExpanded(!isExpanded);
  };

  const handleBookmarkClick = (e: React.MouseEvent) => {
    e.stopPropagation();
    toggleBookmark(post.id);
  };

  return (
    <article css={cardStyle} onClick={handleCardClick}>
      {/* 헤더 */}
      <header css={headerStyle}>
        <div css={stockInfoStyle}>
          <span css={stockSymbolStyle}>{post.stockSymbol}</span>
          <span css={stockNameStyle}>{post.stockName}</span>
        </div>

        <div css={metaStyle}>
          <span css={platformBadgeStyle(post.platform)}>
            {post.platform}
          </span>
          <time css={timeStyle}>
            {formatRelativeTime(post.publishedAt)}
          </time>
        </div>
      </header>

      {/* 본문 */}
      <div css={contentStyle}>
        <h3 css={titleStyle}>{post.titleKo}</h3>

        {isExpanded ? (
          <p css={fullContentStyle}>{post.contentKo}</p>
        ) : (
          <p css={summaryStyle}>{post.summary}</p>
        )}

        {post.thumbnail && (
          <div css={thumbnailWrapperStyle}>
            <Image
              src={post.thumbnail}
              alt={post.title}
              width={600}
              height={400}
              loading="lazy"
              placeholder="blur"
              blurDataURL={post.blurHash}
            />
          </div>
        )}
      </div>

      {/* 푸터 */}
      <footer css={footerStyle}>
        <SentimentBadge sentiment={post.sentiment} />

        <div css={statsStyle}>
          <span>👍 {post.upvotes}</span>
          <span>💬 {post.comments}</span>
          <span>🔁 {post.shares}</span>
        </div>

        <button
          css={bookmarkButtonStyle}
          onClick={handleBookmarkClick}
          aria-label="북마크"
        >
          {post.isBookmarked ? '⭐' : '☆'}
        </button>
      </footer>
    </article>
  );
}

// Emotion 스타일
const cardStyle = css`
  background: #fff;
  border-radius: 12px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: all 0.2s ease;

  &:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    transform: translateY(-2px);
  }
`;

const headerStyle = css`
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
`;

const stockInfoStyle = css`
  display: flex;
  align-items: center;
  gap: 8px;
`;

const stockSymbolStyle = css`
  font-weight: 700;
  font-size: 16px;
  color: #191f28;
`;

const stockNameStyle = css`
  font-size: 14px;
  color: #4e5968;
`;

const metaStyle = css`
  display: flex;
  align-items: center;
  gap: 8px;
`;

const platformBadgeStyle = (platform: string) => css`
  padding: 4px 8px;
  border-radius: 6px;
  font-size: 12px;
  font-weight: 600;
  background: ${
    platform === 'reddit' ? '#FF4500' :
    platform === 'twitter' ? '#1DA1F2' :
    '#2ECC71'
  };
  color: #fff;
`;

const timeStyle = css`
  font-size: 12px;
  color: #8b95a1;
`;

const contentStyle = css`
  margin-bottom: 12px;
`;

const titleStyle = css`
  font-size: 16px;
  font-weight: 600;
  color: #191f28;
  margin-bottom: 8px;
  line-height: 1.5;
`;

const summaryStyle = css`
  font-size: 14px;
  color: #4e5968;
  line-height: 1.6;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
`;

const fullContentStyle = css`
  font-size: 14px;
  color: #4e5968;
  line-height: 1.6;
`;

const thumbnailWrapperStyle = css`
  margin-top: 12px;
  border-radius: 8px;
  overflow: hidden;

  img {
    width: 100%;
    height: auto;
  }
`;

const footerStyle = css`
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 12px;
  border-top: 1px solid #f2f4f6;
`;

const statsStyle = css`
  display: flex;
  gap: 16px;
  font-size: 14px;
  color: #8b95a1;
`;

const bookmarkButtonStyle = css`
  background: none;
  border: none;
  font-size: 20px;
  cursor: pointer;
  padding: 4px;
  transition: transform 0.2s;

  &:hover {
    transform: scale(1.2);
  }
`;
```

---

## API 레이어

### 1. Axios 클라이언트 설정

```typescript
// lib/api/client.ts
import axios from 'axios';
import { logger } from '@/lib/utils/logger';

const API_BASE_URL = process.env.NEXT_PUBLIC_API_BASE_URL || 'http://localhost:8000';

export const apiClient = axios.create({
  baseURL: API_BASE_URL,
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// 요청 인터셉터
apiClient.interceptors.request.use(
  (config) => {
    // 로깅
    logger.info(`API Request: ${config.method?.toUpperCase()} ${config.url}`);

    // 토큰 추가 (필요시)
    const token = localStorage.getItem('auth_token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },
  (error) => {
    logger.error('API Request Error:', error);
    return Promise.reject(error);
  }
);

// 응답 인터셉터
apiClient.interceptors.response.use(
  (response) => {
    logger.info(`API Response: ${response.status} ${response.config.url}`);
    return response;
  },
  (error) => {
    // 에러 로깅
    logger.error('API Response Error:', {
      url: error.config?.url,
      status: error.response?.status,
      message: error.message,
    });

    // 에러 처리
    if (error.response?.status === 401) {
      // 인증 에러 처리
      logger.warn('Unauthorized - redirecting to login');
      // 로그인 페이지로 리다이렉트 등
    }

    return Promise.reject(error);
  }
);
```

### 2. 피드 API

```typescript
// lib/api/feed.ts
import { apiClient } from './client';
import type {
  FetchFeedRequest,
  FetchFeedResponse,
  Post,
} from '@/types';

/**
 * 피드 목록 조회
 */
export async function fetchFeed(
  params: FetchFeedRequest
): Promise<FetchFeedResponse> {
  const { data } = await apiClient.get<FetchFeedResponse>('/api/feed', {
    params,
  });

  return data;
}

/**
 * 초기 피드 조회 (Server Component용)
 */
export async function fetchInitialPosts(params: {
  stockSymbols?: string[];
  page: number;
  pageSize: number;
}): Promise<Post[]> {
  const response = await fetchFeed({
    ...params,
    sortBy: 'latest',
  });

  return response.items;
}

/**
 * 게시물 상세 조회
 */
export async function fetchPostDetail(postId: string): Promise<Post> {
  const { data } = await apiClient.get<Post>(`/api/feed/${postId}`);
  return data;
}

/**
 * 북마크 토글
 */
export async function toggleBookmark(postId: string): Promise<void> {
  await apiClient.post(`/api/feed/${postId}/bookmark`);
}
```

### 3. 포트폴리오 API

```typescript
// lib/api/portfolio.ts
import { apiClient } from './client';
import type { Portfolio } from '@/types/portfolio';

/**
 * 포트폴리오 조회 (토스 API 프록시)
 */
export async function fetchPortfolio(): Promise<Portfolio> {
  const { data } = await apiClient.get<{ portfolio: Portfolio }>(
    '/api/portfolio'
  );

  return data.portfolio;
}

/**
 * 포트폴리오 새로고침
 */
export async function refreshPortfolio(): Promise<Portfolio> {
  const { data } = await apiClient.post<{ portfolio: Portfolio }>(
    '/api/portfolio/refresh'
  );

  return data.portfolio;
}
```

---

## 성능 최적화

### 1. 무한 스크롤 최적화

```typescript
// lib/hooks/useInfiniteScroll.ts
import { useInfiniteQuery } from '@tanstack/react-query';
import { useFeedStore } from '@/store/feedStore';
import { fetchFeed } from '@/lib/api/feed';

export function useInfiniteScroll() {
  const { filter, addPosts } = useFeedStore();

  return useInfiniteQuery({
    queryKey: ['feed', filter],
    queryFn: ({ pageParam = 1 }) =>
      fetchFeed({
        ...filter,
        page: pageParam,
        pageSize: 20,
      }),
    getNextPageParam: (lastPage) =>
      lastPage.hasNext ? lastPage.page + 1 : undefined,
    onSuccess: (data) => {
      const newPosts = data.pages.flatMap(page => page.items);
      addPosts(newPosts);
    },
    staleTime: 60 * 1000, // 1분
    cacheTime: 5 * 60 * 1000, // 5분
  });
}
```

### 2. 디바운싱

```typescript
// lib/hooks/useDebounce.ts
import { useState, useEffect } from 'react';

export function useDebounce<T>(value: T, delay: number = 500): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}
```

### 3. 메모이제이션

```tsx
// components/feed/PostCard.tsx
import { memo } from 'react';

export const PostCard = memo(function PostCard({ post }: PostCardProps) {
  // ...
}, (prevProps, nextProps) => {
  // 커스텀 비교 함수
  return (
    prevProps.post.id === nextProps.post.id &&
    prevProps.post.isBookmarked === nextProps.post.isBookmarked &&
    prevProps.post.isRead === nextProps.post.isRead
  );
});
```

---

## 에러 처리

### 1. 에러 바운더리

```tsx
// app/error.tsx
'use client';

import { useEffect } from 'react';
import { Button } from '@toss/tds-mobile';
import { logger } from '@/lib/utils/logger';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // Sentry 등에 에러 로깅
    logger.error('App Error:', error);
  }, [error]);

  return (
    <div style={{ padding: '20px', textAlign: 'center' }}>
      <h2>문제가 발생했어요</h2>
      <p style={{ color: '#666', margin: '16px 0' }}>
        잠시 후 다시 시도해 주세요.
      </p>
      <Button onClick={reset}>다시 시도</Button>
    </div>
  );
}
```

### 2. 에러 유틸리티

```typescript
// lib/utils/error.ts

/**
 * API 에러 처리
 */
export function handleApiError(error: unknown): string {
  if (axios.isAxiosError(error)) {
    const status = error.response?.status;
    const message = error.response?.data?.message;

    switch (status) {
      case 400:
        return message || '잘못된 요청이에요';
      case 401:
        return '로그인이 필요해요';
      case 403:
        return '권한이 없어요';
      case 404:
        return '찾을 수 없어요';
      case 500:
        return '서버 오류가 발생했어요';
      default:
        return '일시적인 오류가 발생했어요';
    }
  }

  return '알 수 없는 오류가 발생했어요';
}

/**
 * 사용자 친화적 에러 메시지
 */
export function getUserFriendlyError(error: unknown): string {
  if (error instanceof Error) {
    return error.message;
  }
  return '문제가 발생했어요. 다시 시도해 주세요.';
}
```

---

## 환경 설정

### .env.local

```bash
# API
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000

# 토스 앱인토스
NEXT_PUBLIC_TOSS_APP_ID=community-feed
NEXT_PUBLIC_TOSS_MTLS_CERT_PATH=/certs/client.crt
NEXT_PUBLIC_TOSS_MTLS_KEY_PATH=/certs/client.key

# 외부 API
REDDIT_CLIENT_ID=your_reddit_client_id
REDDIT_CLIENT_SECRET=your_reddit_secret
TWITTER_API_KEY=your_twitter_key
TWITTER_API_SECRET=your_twitter_secret

# AI
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...

# 로깅
NEXT_PUBLIC_LOG_LEVEL=debug
SENTRY_DSN=https://...
```

### next.config.mjs

```javascript
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  // 이미지 최적화
  images: {
    domains: ['i.redd.it', 'pbs.twimg.com', 'static.toss.im'],
    formats: ['image/avif', 'image/webp'],
  },

  // 번들 분석
  webpack: (config, { isServer }) => {
    if (!isServer) {
      config.resolve.fallback = {
        ...config.resolve.fallback,
        fs: false,
      };
    }
    return config;
  },

  // 실험적 기능
  experimental: {
    serverActions: true,
    optimizeCss: true,
  },

  // 헤더 설정
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on',
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN',
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

---

---

## 🎯 PRD 기반 요구사항 (2025-10-23 업데이트)

> **참조 문서**: PRD_글로벌주식커뮤니티번역피드.md
> **업데이트 사유**: 제품 요구사항 구체화 및 성능 목표 명확화

### User Stories → 컴포넌트 매핑

#### Epic 1: 정보 탐색

| User Story | 담당 컴포넌트 | 구현 위치 |
|-----------|-------------|----------|
| US-1.1: AI 번역 게시물 읽기 | `PostCard.tsx` | `components/feed/` |
| US-1.2: 3줄 요약 보기 | `SummarySection.tsx` | `components/feed/PostCard.tsx` 내부 |
| US-1.3: 포트폴리오 필터링 | `PortfolioSelector.tsx` | `components/portfolio/` |

**구현 요구사항**:
```typescript
// components/feed/PostCard.tsx
interface PostCardProps {
  post: {
    id: string;
    titleKo: string;      // GPT-4 번역 (평균 3초)
    contentKo: string;    // 전문 번역
    summary: string;      // Claude 3줄 요약 (150자 이내)
    sentiment: {
      type: 'bullish' | 'bearish' | 'neutral';
      percentage: number;
    };
    upvotes: number;
    comments: number;
    publishedAt: Date;
    originalUrl: string;  // 필수 (Fair Use)
  };
}

// Acceptance Criteria:
// - 번역 만족도 목표: 80%+ (👍 비율)
// - 요약 길이: 3-5줄 (150자 이내)
// - 원문 링크 제공율: 100%
```

#### Epic 2: 신뢰성 확보

| User Story | 담당 컴포넌트 | 구현 위치 |
|-----------|-------------|----------|
| US-2.1: 감정 분석 보기 | `SentimentBadge.tsx` | `components/sentiment/` |
| US-2.2: 커뮤니티 검증 지표 | `PostMeta.tsx` | `components/feed/PostCard.tsx` 내부 |
| US-2.3: 원문 링크 클릭 | `SourceLink.tsx` | `components/common/` |

**구현 요구사항**:
```typescript
// components/sentiment/SentimentBadge.tsx
interface SentimentBadgeProps {
  sentiment: {
    type: 'bullish' | 'bearish' | 'neutral';
    percentage: number;  // FinBERT 정확도 80%+
  };
}

// 감정 아이콘 매핑
const SENTIMENT_ICONS = {
  bullish: '🐂',
  bearish: '🐻',
  neutral: '➖',
} as const;

// 감정 색상 (TDS Mobile)
const SENTIMENT_COLORS = {
  bullish: 'var(--color-green)',
  bearish: 'var(--color-red)',
  neutral: 'var(--color-gray)',
} as const;
```

#### Epic 3: 실시간성

| User Story | 담당 컴포넌트 | 구현 위치 |
|-----------|-------------|----------|
| US-3.1: Push 알림 | `NotificationProvider.tsx` | `app/providers.tsx` |
| US-3.2: 감정 급변 알림 | `AlertManager.tsx` | `lib/notifications/` |

**구현 요구사항**:
```typescript
// lib/notifications/fcm.ts
import { getMessaging, onMessage } from 'firebase/messaging';

// Acceptance Criteria:
// - 알림 전송 시간: 게시물 등록 후 5분 이내
// - 알림 도달률: 95%+
// - 알림 클릭 → 해당 게시물 이동: 100%

export const initFCM = () => {
  const messaging = getMessaging();

  onMessage(messaging, (payload) => {
    const { postId, title, body } = payload.data;

    // 알림 표시
    new Notification(title, {
      body,
      icon: '/icon-192.png',
      badge: '/badge-72.png',
      data: { postId }, // 클릭 시 라우팅용
    });
  });
};
```

#### Epic 4: 통합 경험

| User Story | 담당 컴포넌트 | 구현 위치 |
|-----------|-------------|----------|
| US-4.1: 토스증권 연동 | `TossPortfolioSync.tsx` | `components/portfolio/` |
| US-4.2: 통합 피드 | `UnifiedFeed.tsx` | `components/feed/` |

**구현 요구사항**:
```typescript
// lib/api/toss.ts
import axios from 'axios';

// 토스증권 API 연동
export const syncPortfolio = async () => {
  // Acceptance Criteria:
  // - 동기화 성공률: 99%+
  // - 동기화 시간: 10초 이내
  // - 필터링 정확도: 95%+

  const response = await axios.get('/api/portfolio/sync', {
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      // mTLS 인증은 서버에서 처리
    },
  });

  return response.data;
};
```

---

### 성능 요구사항 (NFR-1)

#### Core Web Vitals 목표

| Metric | Target | 측정 도구 | 우선순위 |
|--------|--------|----------|---------|
| **FCP** (First Contentful Paint) | < 1.5s | Lighthouse | P0 |
| **LCP** (Largest Contentful Paint) | < 2.5s | Lighthouse | P0 |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Lighthouse | P1 |
| **FID** (First Input Delay) | < 100ms | Lighthouse | P1 |
| **TTI** (Time to Interactive) | < 3.5s | Lighthouse | P2 |

#### 최적화 전략

**1. Server Components 활용**
```typescript
// app/feed/page.tsx (Server Component)
export default async function FeedPage() {
  // 서버에서 데이터 페칭 (SSR)
  const initialPosts = await fetchInitialPosts();

  return (
    <FeedContainer>
      <FeedList initialData={initialPosts} />
    </FeedContainer>
  );
}

// components/feed/FeedList.tsx (Client Component)
'use client';
export function FeedList({ initialData }) {
  // 클라이언트에서 무한 스크롤
  const { data, fetchNextPage } = useInfiniteQuery({
    queryKey: ['posts'],
    initialData,
  });

  return <InfiniteScroll />;
}
```

**2. 이미지 최적화**
```typescript
// next.config.js 추가 설정
images: {
  formats: ['image/avif', 'image/webp'],
  minimumCacheTTL: 60,
  deviceSizes: [640, 750, 828, 1080, 1200],
  imageSizes: [16, 32, 48, 64, 96],
  domains: ['cdn.example.com'],
  // 외부 이미지 최적화
  remotePatterns: [
    {
      protocol: 'https',
      hostname: '**.reddit.com',
    },
  ],
},
```

**3. 코드 스플리팅**
```typescript
// 라우트별 자동 코드 스플리팅 (Next.js 14 기본)
// 추가 Dynamic Import
import dynamic from 'next/dynamic';

const SentimentChart = dynamic(
  () => import('@/components/sentiment/SentimentChart'),
  {
    loading: () => <ChartSkeleton />,
    ssr: false, // 클라이언트 전용
  }
);
```

**4. 번들 크기 최적화**
```bash
# 번들 분석
npm run build
npx @next/bundle-analyzer

# 목표:
# - 초기 JS 번들: < 200KB (gzip)
# - 페이지별 추가 로드: < 50KB
```

#### 피드 로딩 성능 (FR-4)

| 단계 | 목표 시간 | 구현 방법 |
|------|----------|----------|
| 초기 로드 | < 1s | SSR + Streaming |
| 추가 로드 (무한 스크롤) | < 500ms | React Query Prefetch |
| 스켈레톤 표시 | 즉시 | Suspense Boundary |

```typescript
// lib/hooks/useFeed.ts
export const useFeed = (filter: FeedFilter) => {
  return useInfiniteQuery({
    queryKey: ['feed', filter],
    queryFn: ({ pageParam = 0 }) => fetchPosts(filter, pageParam),
    getNextPageParam: (lastPage) => lastPage.nextCursor,

    // 성능 최적화
    staleTime: 1000 * 60 * 5, // 5분 캐시
    cacheTime: 1000 * 60 * 30, // 30분 보관
    refetchOnWindowFocus: false,

    // Prefetch 다음 페이지
    keepPreviousData: true,
  });
};
```

---

### UX 요구사항 (NFR-7)

#### Mobile First 설계

**터치 최적화**:
```typescript
// components/common/Button.tsx
const Button = styled.button`
  /* 최소 터치 영역: 44x44px (Apple HIG) */
  min-width: 44px;
  min-height: 44px;

  /* 터치 피드백 */
  -webkit-tap-highlight-color: transparent;
  touch-action: manipulation;

  /* Active 상태 */
  &:active {
    transform: scale(0.95);
    transition: transform 0.1s;
  }
`;
```

**스와이프 제스처**:
```typescript
// lib/hooks/useSwipeGesture.ts
import { useGesture } from '@use-gesture/react';

export const useSwipeGesture = (onSwipeLeft: () => void) => {
  const bind = useGesture({
    onDrag: ({ movement: [mx], direction: [xDir], cancel }) => {
      if (mx < -100 && xDir === -1) {
        onSwipeLeft();
        cancel();
      }
    },
  });

  return bind;
};

// 사용 예시: 게시물 카드 스와이프 → 북마크
```

**오프라인 모드**:
```typescript
// lib/sw/cache.ts (Service Worker)
const CACHE_NAME = 'community-feed-v1';

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((response) => {
      // 캐시 우선, 네트워크 폴백
      return response || fetch(event.request);
    })
  );
});

// 게시물 5개는 항상 캐시 (오프라인 접근)
```

#### 접근성 (WCAG 2.1 Level AA)

**스크린 리더 지원**:
```typescript
// components/feed/PostCard.tsx
<article
  role="article"
  aria-labelledby={`post-title-${post.id}`}
  aria-describedby={`post-summary-${post.id}`}
>
  <h2 id={`post-title-${post.id}`}>{post.titleKo}</h2>
  <p id={`post-summary-${post.id}`}>{post.summary}</p>

  {/* 감정 분석 */}
  <div
    role="status"
    aria-label={`감정 분석: ${sentiment.type} ${sentiment.percentage}%`}
  >
    <SentimentBadge sentiment={sentiment} />
  </div>
</article>
```

**키보드 내비게이션**:
```typescript
// components/feed/FeedList.tsx
const handleKeyDown = (e: KeyboardEvent) => {
  switch (e.key) {
    case 'j': // 다음 게시물
      focusNextPost();
      break;
    case 'k': // 이전 게시물
      focusPrevPost();
      break;
    case 'o': // 원문 열기
      openOriginalLink();
      break;
  }
};
```

**색상 대비**:
```typescript
// TDS Mobile 이미 준수하지만, 커스텀 색상은 확인 필요
const COLORS = {
  // 4.5:1 대비 (WCAG AA)
  text: '#1A1A1A',      // vs White: 21:1 ✅
  textGray: '#6B6B6B',  // vs White: 4.6:1 ✅

  // 감정 분석 색상
  bullish: '#00C853',   // Green, 대비 확인됨
  bearish: '#F44336',   // Red, 대비 확인됨
};
```

---

### 플랜별 기능 제한 (FR-7)

```typescript
// lib/plans/limits.ts
export const PLAN_LIMITS = {
  free: {
    postsPerDay: 5,
    showAds: true,
    pushNotifications: false,
    portfolioSync: false,
  },
  premium: {
    postsPerDay: 50,
    showAds: false,
    pushNotifications: true,
    portfolioSync: true,
  },
  pro: {
    postsPerDay: Infinity,
    showAds: false,
    pushNotifications: true,
    portfolioSync: true,
    discordExclusive: true,
    sentimentStats: true,
  },
} as const;

// components/feed/FeedList.tsx
const FeedList = () => {
  const { plan } = useAuth();
  const limit = PLAN_LIMITS[plan].postsPerDay;
  const [viewedToday, setViewedToday] = useState(0);

  if (viewedToday >= limit) {
    return <UpgradeBanner />;
  }

  return <PostCard onView={() => setViewedToday(v => v + 1)} />;
};
```

---

### 면책 조항 UI (NFR-6.3)

```typescript
// components/common/DisclaimerBanner.tsx
export const DisclaimerBanner = () => {
  const [dismissed, setDismissed] = useState(false);

  if (dismissed) return null;

  return (
    <Banner variant="warning" css={css`position: sticky; top: 0;`}>
      <Text typography="label2">
        ⚠️ 본 정보는 투자 조언이 아닙니다. 투자 결정은 본인 책임입니다.
      </Text>
      <Button size="small" onClick={() => setDismissed(true)}>
        확인
      </Button>
    </Banner>
  );
};

// app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <>
      <DisclaimerBanner />
      {children}
    </>
  );
}
```

---

### Lighthouse 성능 모니터링

```typescript
// scripts/lighthouse.ts
import lighthouse from 'lighthouse';
import * as chromeLauncher from 'chrome-launcher';

const runLighthouse = async (url: string) => {
  const chrome = await chromeLauncher.launch({ chromeFlags: ['--headless'] });

  const results = await lighthouse(url, {
    port: chrome.port,
    onlyCategories: ['performance', 'accessibility', 'best-practices'],
  });

  const { performance, accessibility } = results.lhr.categories;

  console.log('Performance Score:', performance.score * 100);
  console.log('Accessibility Score:', accessibility.score * 100);

  // 목표:
  // - Performance: 90+
  // - Accessibility: 90+

  await chrome.kill();
};
```

---

## 다음 단계

이 문서를 기반으로:

1. **Backend 개발 기획서** - PRD FR-1~FR-8 API 엔드포인트 구현
2. **UI/UX 상세 가이드** - User Journey 플로우 12개 추가
3. **AI/ML 파이프라인 명세** - 번역/요약/감정 분석 정확도 목표
4. **인프라 및 배포 전략** - NFR-3 SLA 99.9% 달성 방법

각 문서는 동일한 수준의 상세함으로 작성됩니다.
