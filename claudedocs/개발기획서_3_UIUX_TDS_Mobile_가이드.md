# UI/UX 개발 기획서 - TDS Mobile 구현 가이드

> **작성일**: 2025-10-23
> **대상**: Frontend 개발자, UI/UX 디자이너
> **기술 스택**: TDS Mobile (@toss/tds-mobile), Emotion CSS-in-JS
> **목표**: 토스 디자인 시스템 완벽 준수 + 앱인토스 가이드 100% 적용

---

## 📋 목차

1. [TDS Mobile 설치 및 설정](#tds-mobile-설치-및-설정)
2. [컴포넌트별 사용 가이드](#컴포넌트별-사용-가이드)
3. [레이아웃 구조](#레이아웃-구조)
4. [UX 라이팅 원칙](#ux-라이팅-원칙)
5. [다크 모드 지원](#다크-모드-지원)
6. [접근성 (Accessibility)](#접근성-accessibility)
7. [모바일 최적화](#모바일-최적화)

---

## TDS Mobile 설치 및 설정

### 1. 패키지 설치

```bash
npm install @toss/tds-mobile @toss/tds-mobile-ait @emotion/react @emotion/styled
```

### 2. Provider 설정

```tsx
// app/providers.tsx
'use client';

import { TDSMobileAITProvider } from '@toss/tds-mobile-ait';
import { ThemeProvider } from '@emotion/react';
import { theme } from '@/styles/theme';

export default function Providers({ children }: { children: React.ReactNode }) {
  return (
    <TDSMobileAITProvider>
      <ThemeProvider theme={theme}>
        {children}
      </ThemeProvider>
    </TDSMobileAITProvider>
  );
}
```

```tsx
// app/layout.tsx
import Providers from './providers';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ko">
      <body>
        <Providers>
          {children}
        </Providers>
      </body>
    </html>
  );
}
```

### 3. 테마 설정

```typescript
// styles/theme.ts
import { css } from '@emotion/react';

export const theme = {
  colors: {
    // Primary (토스 블루)
    primary: '#3182F6',
    primaryLight: '#4E9FF7',
    primaryDark: '#1B64DA',

    // Grayscale
    gray900: '#191F28',
    gray800: '#333D4B',
    gray700: '#4E5968',
    gray600: '#6B7684',
    gray500: '#8B95A1',
    gray400: '#B0B8C1',
    gray300: '#C9CDD2',
    gray200: '#E5E8EB',
    gray100: '#F2F4F6',
    gray50: '#F9FAFB',

    // Semantic
    success: '#00C853',
    error: '#F44336',
    warning: '#FF9800',
    info: '#2196F3',

    // Background
    bgWhite: '#FFFFFF',
    bgGray: '#F9FAFB',
  },

  typography: {
    // 폰트 크기 (해요체 사용)
    h1: css`
      font-size: 24px;
      font-weight: 700;
      line-height: 1.4;
    `,
    h2: css`
      font-size: 20px;
      font-weight: 700;
      line-height: 1.4;
    `,
    h3: css`
      font-size: 18px;
      font-weight: 600;
      line-height: 1.5;
    `,
    body1: css`
      font-size: 16px;
      font-weight: 400;
      line-height: 1.6;
    `,
    body2: css`
      font-size: 14px;
      font-weight: 400;
      line-height: 1.6;
    `,
    caption: css`
      font-size: 12px;
      font-weight: 400;
      line-height: 1.5;
    `,
  },

  spacing: {
    xs: '4px',
    sm: '8px',
    md: '12px',
    lg: '16px',
    xl: '20px',
    xxl: '24px',
  },

  borderRadius: {
    sm: '6px',
    md: '8px',
    lg: '12px',
    xl: '16px',
    full: '9999px',
  },

  shadows: {
    sm: '0 1px 2px rgba(0, 0, 0, 0.05)',
    md: '0 2px 8px rgba(0, 0, 0, 0.1)',
    lg: '0 4px 16px rgba(0, 0, 0, 0.15)',
  },
};
```

---

## 컴포넌트별 사용 가이드

### 1. 버튼 (Button)

```tsx
import { Button } from '@toss/tds-mobile';

// ✅ Primary 버튼
<Button variant="primary" size="large" onClick={handleClick}>
  피드 새로고침
</Button>

// ✅ Secondary 버튼
<Button variant="secondary" size="medium">
  필터 설정
</Button>

// ✅ Text 버튼
<Button variant="text" size="small">
  더 보기
</Button>

// ✅ 아이콘 버튼
<Button variant="primary" leftIcon={<RefreshIcon />}>
  새로고침
</Button>

// ✅ 로딩 상태
<Button variant="primary" loading disabled>
  로딩 중...
</Button>
```

**규칙**:
- Primary: 주요 액션 (1개만)
- Secondary: 보조 액션
- Text: 덜 중요한 액션
- "해요체" 필수: "피드 새로고침해요" (❌ "새로고침" ✅ "새로고침하기")

### 2. 카드 (Card)

```tsx
import { Card } from '@toss/tds-mobile';
import { css } from '@emotion/react';

<Card
  css={css`
    padding: 16px;
    margin-bottom: 12px;
    border-radius: 12px;
  `}
  onClick={handleCardClick}
>
  {/* 카드 콘텐츠 */}
  <h3>엔비디아 (NVDA)</h3>
  <p>실적 발표 후 긍정 반응 88%...</p>
</Card>
```

### 3. 칩 (Chip)

```tsx
import { Chip } from '@toss/tds-mobile';

// ✅ 종목 칩
<Chip
  label="NVDA"
  variant="filled"
  color="primary"
  onDelete={handleDelete}
/>

// ✅ 플랫폼 배지
<Chip label="Reddit" variant="outlined" size="small" />

// ✅ 감정 배지
<Chip
  label="🐂 Bullish 76%"
  variant="filled"
  color="success"
/>
```

### 4. 입력 필드 (TextField)

```tsx
import { TextField } from '@toss/tds-mobile';

<TextField
  label="종목 검색"
  placeholder="종목명 또는 티커를 입력해 주세요"
  value={searchQuery}
  onChange={(e) => setSearchQuery(e.target.value)}
  helperText="예: 엔비디아, NVDA"
  error={error}
  errorMessage={errorMessage}
  leftIcon={<SearchIcon />}
/>
```

**UX 라이팅**:
- ✅ "종목명을 입력해 주세요" (해요체)
- ❌ "종목명 입력" (명사형)

### 5. 바텀 시트 (BottomSheet)

```tsx
import { BottomSheet } from '@toss/tds-mobile';

const [isOpen, setIsOpen] = useState(false);

<BottomSheet
  isOpen={isOpen}
  onClose={() => setIsOpen(false)}
  title="필터 설정"
>
  <div css={css`padding: 20px;`}>
    {/* 필터 콘텐츠 */}
    <h3>플랫폼 선택</h3>
    <Checkbox label="Reddit" />
    <Checkbox label="Twitter" />
    <Checkbox label="Stocktwits" />

    <Button
      variant="primary"
      size="large"
      onClick={() => setIsOpen(false)}
      css={css`margin-top: 20px; width: 100%;`}
    >
      적용하기
    </Button>
  </div>
</BottomSheet>
```

### 6. 토스트 (Toast)

```tsx
import { Toast, useToast } from '@toss/tds-mobile';

function MyComponent() {
  const { showToast } = useToast();

  const handleSuccess = () => {
    showToast({
      message: '북마크에 추가했어요',
      type: 'success',
      duration: 3000,
    });
  };

  const handleError = () => {
    showToast({
      message: '일시적인 오류가 발생했어요. 다시 시도해 주세요.',
      type: 'error',
      duration: 5000,
    });
  };

  return (
    <>
      <Button onClick={handleSuccess}>북마크 추가</Button>
      <Toast />
    </>
  );
}
```

**메시지 규칙**:
- ✅ "추가했어요" (완료 시 과거형)
- ✅ "다시 시도해 주세요" (정중한 요청)
- ❌ "추가되었습니다" (격식체)
- ❌ "실패" (부정적 표현)

### 7. 스켈레톤 (Skeleton)

```tsx
import { Skeleton } from '@toss/tds-mobile';

function PostCardSkeleton() {
  return (
    <Card css={css`padding: 16px;`}>
      <Skeleton width="60%" height={20} />
      <Skeleton width="100%" height={16} css={css`margin-top: 8px;`} />
      <Skeleton width="100%" height={16} />
      <Skeleton width="80%" height={16} />
      <Skeleton width="100%" height={200} css={css`margin-top: 12px;`} />
    </Card>
  );
}
```

### 8. 탭 (Tabs)

```tsx
import { Tabs, Tab } from '@toss/tds-mobile';

const [activeTab, setActiveTab] = useState(0);

<Tabs value={activeTab} onChange={setActiveTab}>
  <Tab label="전체" />
  <Tab label="긍정" />
  <Tab label="부정" />
</Tabs>
```

---

## 레이아웃 구조

### 1. 메인 레이아웃

```tsx
// components/layout/MainLayout.tsx
'use client';

import { css } from '@emotion/react';
import { Header } from './Header';
import { Navigation } from './Navigation';

export function MainLayout({ children }: { children: React.ReactNode }) {
  return (
    <div css={mainLayoutStyle}>
      <Header />
      <main css={mainContentStyle}>
        {children}
      </main>
      <Navigation />
    </div>
  );
}

const mainLayoutStyle = css`
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background: #F9FAFB;
`;

const mainContentStyle = css`
  flex: 1;
  padding: 16px;
  padding-bottom: 80px; /* Navigation 높이만큼 */
  max-width: 768px;
  margin: 0 auto;
  width: 100%;
`;
```

### 2. 헤더

```tsx
// components/layout/Header.tsx
'use client';

import { css } from '@emotion/react';
import { IconButton } from '@toss/tds-mobile';
import { MenuIcon, SettingsIcon } from '@/components/icons';

export function Header() {
  return (
    <header css={headerStyle}>
      <div css={headerContentStyle}>
        <h1 css={titleStyle}>글로벌 주식 커뮤니티</h1>

        <div css={actionsStyle}>
          <IconButton onClick={handleSettings}>
            <SettingsIcon />
          </IconButton>
        </div>
      </div>
    </header>
  );
}

const headerStyle = css`
  position: sticky;
  top: 0;
  z-index: 100;
  background: #fff;
  border-bottom: 1px solid #E5E8EB;
`;

const headerContentStyle = css`
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  max-width: 768px;
  margin: 0 auto;
`;

const titleStyle = css`
  font-size: 18px;
  font-weight: 700;
  color: #191F28;
`;

const actionsStyle = css`
  display: flex;
  gap: 8px;
`;
```

### 3. 하단 네비게이션

```tsx
// components/layout/Navigation.tsx
'use client';

import { css } from '@emotion/react';
import { usePathname, useRouter } from 'next/navigation';
import { HomeIcon, SearchIcon, BookmarkIcon, SettingsIcon } from '@/components/icons';

export function Navigation() {
  const pathname = usePathname();
  const router = useRouter();

  const navItems = [
    { path: '/', icon: HomeIcon, label: '홈' },
    { path: '/search', icon: SearchIcon, label: '검색' },
    { path: '/bookmarks', icon: BookmarkIcon, label: '북마크' },
    { path: '/settings', icon: SettingsIcon, label: '설정' },
  ];

  return (
    <nav css={navStyle}>
      <div css={navContentStyle}>
        {navItems.map((item) => {
          const Icon = item.icon;
          const isActive = pathname === item.path;

          return (
            <button
              key={item.path}
              css={navItemStyle(isActive)}
              onClick={() => router.push(item.path)}
            >
              <Icon />
              <span>{item.label}</span>
            </button>
          );
        })}
      </div>
    </nav>
  );
}

const navStyle = css`
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: #fff;
  border-top: 1px solid #E5E8EB;
  z-index: 100;
`;

const navContentStyle = css`
  display: flex;
  justify-content: space-around;
  max-width: 768px;
  margin: 0 auto;
  padding: 8px 0;
`;

const navItemStyle = (isActive: boolean) => css`
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  padding: 8px 16px;
  border: none;
  background: none;
  cursor: pointer;
  color: ${isActive ? '#3182F6' : '#8B95A1'};
  font-size: 12px;
  font-weight: ${isActive ? 600 : 400};
  transition: color 0.2s;

  svg {
    width: 24px;
    height: 24px;
  }
`;
```

---

## UX 라이팅 원칙

### 1. 해요체 사용 (필수)

| ❌ 잘못된 예 | ✅ 올바른 예 |
|------------|------------|
| 저장되었습니다 | 저장했어요 |
| 다시 시도하십시오 | 다시 시도해 주세요 |
| 로딩 중 | 불러오는 중이에요 |
| 에러 발생 | 문제가 발생했어요 |
| 필터 적용 | 필터를 적용할게요 |

### 2. 능동형 문장

| ❌ 수동형 | ✅ 능동형 |
|---------|---------|
| 게시물이 로드됩니다 | 게시물을 불러올게요 |
| 필터가 적용됩니다 | 필터를 적용할게요 |
| 북마크에 추가됨 | 북마크에 추가했어요 |

### 3. 긍정적 표현

| ❌ 부정적 | ✅ 긍정적 |
|---------|---------|
| 실패했습니다 | 다시 시도해 주세요 |
| 오류 발생 | 일시적인 문제가 발생했어요 |
| 잘못된 입력 | 다시 확인해 주세요 |
| 데이터 없음 | 아직 데이터가 없어요 |

### 4. 명확한 안내

```tsx
// ❌ 모호한 표현
<EmptyState
  message="데이터가 없습니다"
  action="확인"
/>

// ✅ 명확한 안내
<EmptyState
  message="아직 북마크한 게시물이 없어요"
  description="마음에 드는 게시물을 북마크해 보세요"
  action="피드 보러 가기"
/>
```

---

## 다크 모드 지원

```tsx
// hooks/useDarkMode.ts
import { useState, useEffect } from 'react';

export function useDarkMode() {
  const [isDark, setIsDark] = useState(false);

  useEffect(() => {
    const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)');
    setIsDark(mediaQuery.matches);

    const handler = (e: MediaQueryListEvent) => setIsDark(e.matches);
    mediaQuery.addEventListener('change', handler);

    return () => mediaQuery.removeEventListener('change', handler);
  }, []);

  return { isDark, toggleDarkMode: () => setIsDark(!isDark) };
}
```

```tsx
// styles/theme.ts (다크 모드 확장)
export const darkTheme = {
  colors: {
    primary: '#4E9FF7',
    gray900: '#F9FAFB',
    gray800: '#E5E8EB',
    gray700: '#C9CDD2',
    // ... 반전된 색상
    bgWhite: '#191F28',
    bgGray: '#1F2937',
  },
};
```

---

## 접근성 (Accessibility)

### 1. ARIA 레이블

```tsx
<button
  aria-label="북마크 추가"
  aria-pressed={isBookmarked}
  onClick={handleBookmark}
>
  <BookmarkIcon />
</button>

<input
  type="search"
  aria-label="종목 검색"
  aria-describedby="search-help"
  placeholder="종목명 또는 티커"
/>
<span id="search-help" className="sr-only">
  엔비디아, NVDA 등으로 검색할 수 있어요
</span>
```

### 2. 키보드 네비게이션

```tsx
<div
  role="button"
  tabIndex={0}
  onClick={handleClick}
  onKeyDown={(e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      handleClick();
    }
  }}
>
  클릭 가능한 영역
</div>
```

### 3. 색상 대비 (WCAG AA)

```typescript
// 최소 4.5:1 대비율 준수
const colors = {
  textOnWhite: '#191F28',    // 대비 15.8:1 ✅
  textOnPrimary: '#FFFFFF',  // 대비 4.7:1 ✅
  grayOnWhite: '#6B7684',    // 대비 4.6:1 ✅
};
```

---

## 모바일 최적화

### 1. 터치 영역 (최소 44x44px)

```tsx
const buttonStyle = css`
  min-width: 44px;
  min-height: 44px;
  padding: 12px 16px;
`;
```

### 2. 안전 영역 (Safe Area)

```tsx
const pageStyle = css`
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
`;
```

### 3. 무한 스크롤 최적화

```tsx
import { useInView } from 'react-intersection-observer';

function FeedList() {
  const { ref, inView } = useInView({
    threshold: 0.1,
    rootMargin: '200px', // 200px 미리 로딩
  });

  useEffect(() => {
    if (inView) {
      fetchNextPage();
    }
  }, [inView]);

  return (
    <div>
      {posts.map((post) => <PostCard key={post.id} post={post} />)}
      <div ref={ref} />
    </div>
  );
}
```

### 4. 이미지 레이지 로딩

```tsx
<Image
  src={thumbnail}
  alt={title}
  loading="lazy"
  placeholder="blur"
  blurDataURL={blurHash}
/>
```

---

## 실전 예제: PostCard 완전체

```tsx
'use client';

import { Card, Chip, IconButton } from '@toss/tds-mobile';
import { css } from '@emotion/react';
import Image from 'next/image';
import { BookmarkIcon, ShareIcon } from '@/components/icons';
import { formatRelativeTime } from '@/lib/utils/date';
import type { Post } from '@/types/feed';

interface PostCardProps {
  post: Post;
  onBookmark?: (postId: string) => void;
  onShare?: (post: Post) => void;
}

export function PostCard({ post, onBookmark, onShare }: PostCardProps) {
  return (
    <Card css={cardStyle} role="article" aria-label={`${post.stockName} 게시물`}>
      {/* 헤더 */}
      <header css={headerStyle}>
        <div css={stockInfoStyle}>
          <Chip
            label={post.stockSymbol}
            variant="filled"
            color="primary"
            size="small"
          />
          <span css={stockNameStyle}>{post.stockName}</span>
        </div>

        <div css={metaStyle}>
          <Chip
            label={post.platform}
            variant="outlined"
            size="small"
          />
          <time css={timeStyle} dateTime={post.publishedAt.toISOString()}>
            {formatRelativeTime(post.publishedAt)}
          </time>
        </div>
      </header>

      {/* 본문 */}
      <div css={contentStyle}>
        <h3 css={titleStyle}>{post.titleKo}</h3>
        <p css={summaryStyle}>{post.summary}</p>

        {post.thumbnail && (
          <div css={thumbnailStyle}>
            <Image
              src={post.thumbnail}
              alt=""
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
        <Chip
          label={`${post.sentiment.type === 'bullish' ? '🐂' : '🐻'} ${post.sentiment.score}%`}
          variant="filled"
          color={post.sentiment.type === 'bullish' ? 'success' : 'error'}
        />

        <div css={statsStyle}>
          <span>👍 {post.upvotes}</span>
          <span>💬 {post.comments}</span>
        </div>

        <div css={actionsStyle}>
          <IconButton
            aria-label="북마크"
            aria-pressed={post.isBookmarked}
            onClick={() => onBookmark?.(post.id)}
          >
            <BookmarkIcon filled={post.isBookmarked} />
          </IconButton>

          <IconButton
            aria-label="공유"
            onClick={() => onShare?.(post)}
          >
            <ShareIcon />
          </IconButton>
        </div>
      </footer>
    </Card>
  );
}

// Styles
const cardStyle = css`
  padding: 16px;
  margin-bottom: 12px;
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  transition: all 0.2s ease;

  &:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }

  &:active {
    transform: scale(0.98);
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

const stockNameStyle = css`
  font-size: 14px;
  color: #4E5968;
`;

const metaStyle = css`
  display: flex;
  align-items: center;
  gap: 8px;
`;

const timeStyle = css`
  font-size: 12px;
  color: #8B95A1;
`;

const contentStyle = css`
  margin-bottom: 12px;
`;

const titleStyle = css`
  font-size: 16px;
  font-weight: 600;
  color: #191F28;
  margin-bottom: 8px;
  line-height: 1.5;
`;

const summaryStyle = css`
  font-size: 14px;
  color: #4E5968;
  line-height: 1.6;
`;

const thumbnailStyle = css`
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
  align-items: center;
  justify-content: space-between;
  padding-top: 12px;
  border-top: 1px solid #F2F4F6;
`;

const statsStyle = css`
  display: flex;
  gap: 16px;
  font-size: 14px;
  color: #8B95A1;
`;

const actionsStyle = css`
  display: flex;
  gap: 8px;
`;
```

---

## 🎯 PRD 기반 UI/UX 요구사항

> **기반 문서**: `PRD_글로벌주식커뮤니티번역피드.md`
> **업데이트**: 2025-10-24
> **목적**: PRD의 User Stories 및 NFR을 TDS Mobile UI/UX로 구현

---

### 1. User Stories → UI Component 매핑

#### Epic 1: 정보 탐색 (Information Discovery)

| User Story | UI Component | TDS Mobile 구현 | 우선순위 |
|-----------|-------------|----------------|---------|
| **US-1.1**: AI 번역 게시물 읽기 | `PostCard.tsx` | Card + Text + Badge | P0 (MVP) |
| **US-1.2**: 3줄 요약 보기 | `SummarySection.tsx` | ExpandableText | P0 (MVP) |
| **US-1.3**: 포트폴리오 필터링 | `PortfolioFilter.tsx` | BottomSheet + Checkbox | P1 (Phase 1) |

```tsx
// US-1.1: AI 번역 게시물 읽기
// components/feed/PostCard.tsx

import { Card, Chip, Text } from '@toss/tds-mobile';
import { css } from '@emotion/react';

/**
 * User Story: US-1.1 AI 번역된 게시물 읽기
 *
 * Acceptance Criteria:
 * - Reddit r/wallstreetbets 게시물이 한글로 번역되어 표시
 * - GPT-4 Turbo 번역 사용
 * - 금융 용어 정확 번역
 * - 평균 3초 이내 번역 완료
 *
 * NFR-7: UX 요구사항
 * - Mobile First 디자인
 * - WCAG 2.1 Level AA 준수
 * - 키보드 네비게이션 지원
 */

interface PostCardProps {
  post: {
    id: string;
    titleKo: string;      // GPT-4 번역 제목
    contentKo: string;    // GPT-4 번역 본문
    summary: string;      // Claude 3줄 요약 (150자 이내)
    sentiment: {
      type: 'bullish' | 'bearish' | 'neutral';
      percentage: number;
    };
    upvotes: number;
    comments: number;
    publishedAt: Date;
    originalUrl: string;  // Fair Use 필수
    platform: 'reddit' | 'twitter' | 'stocktwits';
    stockSymbol: string;
  };
}

export function PostCard({ post }: PostCardProps) {
  return (
    <Card
      css={cardStyle}
      role="article"
      aria-labelledby={`post-title-${post.id}`}
      aria-describedby={`post-summary-${post.id}`}
    >
      {/* 헤더: 종목 + 플랫폼 */}
      <div css={headerStyle}>
        <Chip
          label={post.stockSymbol}
          variant="filled"
          color="primary"
          size="small"
        />
        <Chip
          label={post.platform.toUpperCase()}
          variant="outlined"
          size="small"
        />
      </div>

      {/* 본문: 번역된 제목 + 3줄 요약 */}
      <h2 id={`post-title-${post.id}`} css={titleStyle}>
        {post.titleKo}
      </h2>

      <p id={`post-summary-${post.id}`} css={summaryStyle}>
        {post.summary}
      </p>

      {/* 푸터: 감정 분석 + 커뮤니티 지표 */}
      <div css={footerStyle}>
        <Chip
          label={`${getSentimentIcon(post.sentiment.type)} ${post.sentiment.percentage}%`}
          variant="filled"
          color={getSentimentColor(post.sentiment.type)}
        />

        <div css={statsStyle}>
          <Text typography="caption" color="gray600">
            👍 {post.upvotes.toLocaleString()}
          </Text>
          <Text typography="caption" color="gray600">
            💬 {post.comments.toLocaleString()}
          </Text>
        </div>

        {/* US-2.3: 원문 링크 (Fair Use 필수) */}
        <a
          href={post.originalUrl}
          target="_blank"
          rel="noopener noreferrer"
          css={linkStyle}
          aria-label="원문 보기"
        >
          원문 →
        </a>
      </div>
    </Card>
  );
}

// Helper functions
const getSentimentIcon = (type: string) => {
  switch (type) {
    case 'bullish': return '🐂';
    case 'bearish': return '🐻';
    default: return '➖';
  }
};

const getSentimentColor = (type: string): 'success' | 'error' | 'gray' => {
  switch (type) {
    case 'bullish': return 'success';
    case 'bearish': return 'error';
    default: return 'gray';
  }
};

// Styles (NFR-7: Mobile First + WCAG AA)
const cardStyle = css`
  padding: 16px;
  margin-bottom: 12px;
  border-radius: 12px;
  background: var(--color-white);
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);

  /* NFR-7.2: 터치 영역 최소 44x44px */
  min-height: 44px;

  /* NFR-7.3: 애니메이션 */
  transition: all 0.2s ease;

  &:active {
    transform: scale(0.98);
  }
`;

const titleStyle = css`
  font-size: 16px;
  font-weight: 600;
  line-height: 1.5;
  color: var(--color-gray900);
  margin: 12px 0 8px;

  /* WCAG AA: 색상 대비 4.5:1 이상 */
`;

const summaryStyle = css`
  font-size: 14px;
  line-height: 1.6;
  color: var(--color-gray700);

  /* US-1.2: 3줄 요약 (150자 이내) */
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
`;
```

```tsx
// US-1.2: 3줄 요약 보기 (확장 가능)
// components/feed/SummarySection.tsx

import { useState } from 'react';
import { Button, Text } from '@toss/tds-mobile';
import { css } from '@emotion/react';

/**
 * User Story: US-1.2 3줄 요약 보기
 *
 * Acceptance Criteria:
 * - 500자 이상 게시물은 자동 3줄 요약 표시
 * - Claude 3.5 Sonnet 사용
 * - 요약 길이: 3-5줄 (150자 이내)
 * - 핵심 투자 인사이트 포함
 * - 중요 수치 보존
 */

interface SummarySectionProps {
  summary: string;      // 3줄 요약
  fullContent: string;  // 전체 번역 본문
}

export function SummarySection({ summary, fullContent }: SummarySectionProps) {
  const [isExpanded, setIsExpanded] = useState(false);
  const shouldShowExpandButton = fullContent.length > 500;

  return (
    <div css={containerStyle}>
      {/* 요약 (항상 표시) */}
      <Text typography="body2" color="gray700" css={summaryStyle}>
        {summary}
      </Text>

      {/* 전체 보기 버튼 (500자 이상일 때만) */}
      {shouldShowExpandButton && !isExpanded && (
        <Button
          variant="text"
          size="small"
          onClick={() => setIsExpanded(true)}
          css={buttonStyle}
        >
          전체 보기 →
        </Button>
      )}

      {/* 전문 번역 (확장 시) */}
      {isExpanded && (
        <div css={fullContentStyle}>
          <Text typography="body2" color="gray800">
            {fullContent}
          </Text>

          <Button
            variant="text"
            size="small"
            onClick={() => setIsExpanded(false)}
            css={buttonStyle}
          >
            접기 ↑
          </Button>
        </div>
      )}
    </div>
  );
}

const containerStyle = css`
  margin: 12px 0;
`;

const summaryStyle = css`
  line-height: 1.6;
  margin-bottom: 8px;
`;

const fullContentStyle = css`
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px solid var(--color-gray200);
`;

const buttonStyle = css`
  padding: 4px 0;
  font-size: 14px;
  color: var(--color-primary);
`;
```

```tsx
// US-1.3: 포트폴리오 기반 필터링
// components/portfolio/PortfolioFilter.tsx

import { useState } from 'react';
import { BottomSheet, Checkbox, Button, Text } from '@toss/tds-mobile';
import { css } from '@emotion/react';

/**
 * User Story: US-1.3 포트폴리오 기반 필터링
 *
 * Acceptance Criteria:
 * - 토스증권 포트폴리오 자동 동기화
 * - "내 종목만" 필터 토글
 * - 보유 종목 관련 게시물만 표시
 * - 필터링 정확도 95%+
 */

interface PortfolioFilterProps {
  isOpen: boolean;
  onClose: () => void;
  portfolioStocks: Array<{
    symbol: string;
    name: string;
    quantity: number;
  }>;
  selectedStocks: string[];
  onApply: (selectedStocks: string[]) => void;
}

export function PortfolioFilter({
  isOpen,
  onClose,
  portfolioStocks,
  selectedStocks: initialSelected,
  onApply,
}: PortfolioFilterProps) {
  const [selectedStocks, setSelectedStocks] = useState(initialSelected);
  const [showMyStocksOnly, setShowMyStocksOnly] = useState(false);

  const handleToggleStock = (symbol: string) => {
    setSelectedStocks((prev) =>
      prev.includes(symbol)
        ? prev.filter((s) => s !== symbol)
        : [...prev, symbol]
    );
  };

  const handleApply = () => {
    onApply(selectedStocks);
    onClose();
  };

  return (
    <BottomSheet
      isOpen={isOpen}
      onClose={onClose}
      title="종목 필터"
    >
      <div css={containerStyle}>
        {/* 내 종목만 토글 */}
        <div css={toggleSectionStyle}>
          <Checkbox
            checked={showMyStocksOnly}
            onChange={(e) => setShowMyStocksOnly(e.target.checked)}
            label="내 포트폴리오 종목만 보기"
          />
          <Text typography="caption" color="gray600" css={helperStyle}>
            {portfolioStocks.length}개 보유 종목
          </Text>
        </div>

        {/* 종목 선택 */}
        <div css={stockListStyle}>
          <Text typography="label2" color="gray900" css={labelStyle}>
            종목 선택
          </Text>

          {portfolioStocks.map((stock) => (
            <div key={stock.symbol} css={stockItemStyle}>
              <Checkbox
                checked={selectedStocks.includes(stock.symbol)}
                onChange={() => handleToggleStock(stock.symbol)}
                label={
                  <div css={stockLabelStyle}>
                    <Text typography="body2" color="gray900">
                      {stock.symbol}
                    </Text>
                    <Text typography="caption" color="gray600">
                      {stock.name} · {stock.quantity}주
                    </Text>
                  </div>
                }
              />
            </div>
          ))}
        </div>

        {/* 적용 버튼 */}
        <Button
          variant="primary"
          size="large"
          onClick={handleApply}
          css={applyButtonStyle}
        >
          적용하기 ({selectedStocks.length}개 선택)
        </Button>
      </div>
    </BottomSheet>
  );
}

const containerStyle = css`
  padding: 20px;
`;

const toggleSectionStyle = css`
  padding-bottom: 20px;
  border-bottom: 1px solid var(--color-gray200);
  margin-bottom: 20px;
`;

const helperStyle = css`
  margin-top: 4px;
  margin-left: 28px;
`;

const stockListStyle = css`
  max-height: 400px;
  overflow-y: auto;
`;

const labelStyle = css`
  margin-bottom: 12px;
`;

const stockItemStyle = css`
  margin-bottom: 8px;
`;

const stockLabelStyle = css`
  display: flex;
  flex-direction: column;
  gap: 2px;
`;

const applyButtonStyle = css`
  width: 100%;
  margin-top: 20px;
`;
```

#### Epic 2: 신뢰성 확보 (Trust & Confidence)

| User Story | UI Component | TDS Mobile 구현 | 우선순위 |
|-----------|-------------|----------------|---------|
| **US-2.1**: 감정 분석 보기 | `SentimentBadge.tsx` | Chip + Icon | P1 (Phase 1) |
| **US-2.2**: 커뮤니티 검증 지표 | `CommunityStats.tsx` | Text + Badge | P0 (MVP) |
| **US-2.3**: 원문 링크 클릭 | Link in `PostCard.tsx` | Anchor tag | P0 (MVP) |

```tsx
// US-2.1: 감정 분석 보기
// components/sentiment/SentimentBadge.tsx

import { Chip } from '@toss/tds-mobile';
import { css } from '@emotion/react';

/**
 * User Story: US-2.1 감정 분석 보기
 *
 * Acceptance Criteria:
 * - Bullish/Bearish/Neutral 감정 표시
 * - FinBERT 모델 사용
 * - 종목별 전체 감정 통계 제공 (예: "NVDA Bullish 75%")
 * - 감정 분석 정확도 80%+
 */

interface SentimentBadgeProps {
  sentiment: {
    type: 'bullish' | 'bearish' | 'neutral';
    percentage: number;
    confidence: number;
  };
  showConfidence?: boolean;
}

export function SentimentBadge({ sentiment, showConfidence = false }: SentimentBadgeProps) {
  const { icon, color, label } = getSentimentConfig(sentiment.type);

  return (
    <div css={containerStyle}>
      <Chip
        label={`${icon} ${label} ${sentiment.percentage}%`}
        variant="filled"
        color={color}
        size="small"
        css={chipStyle}
        aria-label={`감정 분석: ${label} ${sentiment.percentage}퍼센트`}
      />

      {showConfidence && (
        <span css={confidenceStyle}>
          신뢰도 {Math.round(sentiment.confidence * 100)}%
        </span>
      )}
    </div>
  );
}

const getSentimentConfig = (type: string) => {
  switch (type) {
    case 'bullish':
      return { icon: '🐂', color: 'success' as const, label: 'Bullish' };
    case 'bearish':
      return { icon: '🐻', color: 'error' as const, label: 'Bearish' };
    default:
      return { icon: '➖', color: 'gray' as const, label: 'Neutral' };
  }
};

const containerStyle = css`
  display: flex;
  align-items: center;
  gap: 8px;
`;

const chipStyle = css`
  font-weight: 600;
`;

const confidenceStyle = css`
  font-size: 12px;
  color: var(--color-gray600);
`;
```

#### Epic 3: 실시간성 (Real-time Alerts)

| User Story | UI Component | TDS Mobile 구현 | 우선순위 |
|-----------|-------------|----------------|---------|
| **US-3.1**: 중요 정보 알림 | `NotificationSettings.tsx` | BottomSheet + Switch | P1 (Phase 1) |
| **US-3.2**: 부정적 의견 급증 알림 | `AlertBanner.tsx` | Banner | P2 (Phase 2) |

```tsx
// US-3.1: 중요 정보 알림 설정
// components/notifications/NotificationSettings.tsx

import { Switch, Text, BottomSheet, Button } from '@toss/tds-mobile';
import { css } from '@emotion/react';
import { useState } from 'react';

/**
 * User Story: US-3.1 중요 정보 알림 받기
 *
 * Acceptance Criteria:
 * - Push 알림 전송
 * - 알림 조건 설정 가능 (종목, 감정 변화, 인기도)
 * - 게시물 등록 후 5분 이내 알림 전송
 * - 알림 클릭 시 해당 게시물 이동
 */

interface NotificationSettingsProps {
  isOpen: boolean;
  onClose: () => void;
}

export function NotificationSettings({ isOpen, onClose }: NotificationSettingsProps) {
  const [settings, setSettings] = useState({
    enabled: false,
    portfolioOnly: false,
    bullishAlerts: true,
    bearishAlerts: true,
    minImportance: 70,
  });

  const handleToggle = (key: keyof typeof settings) => {
    setSettings((prev) => ({ ...prev, [key]: !prev[key] }));
  };

  const handleSave = async () => {
    // FCM 토큰 등록
    const token = await requestFCMToken();

    // API 호출: POST /api/v1/notifications/subscribe
    await fetch('/api/v1/notifications/subscribe', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        fcm_token: token,
        filters: {
          portfolio_only: settings.portfolioOnly,
          sentiment_types: [
            settings.bullishAlerts && 'bullish',
            settings.bearishAlerts && 'bearish',
          ].filter(Boolean),
          min_importance: settings.minImportance,
        },
      }),
    });

    onClose();
  };

  return (
    <BottomSheet isOpen={isOpen} onClose={onClose} title="알림 설정">
      <div css={containerStyle}>
        {/* 알림 ON/OFF */}
        <div css={settingItemStyle}>
          <div>
            <Text typography="label1" color="gray900">
              알림 받기
            </Text>
            <Text typography="caption" color="gray600">
              중요 정보를 실시간으로 받아보세요
            </Text>
          </div>
          <Switch
            checked={settings.enabled}
            onChange={() => handleToggle('enabled')}
          />
        </div>

        {settings.enabled && (
          <>
            {/* 내 종목만 */}
            <div css={settingItemStyle}>
              <div>
                <Text typography="label1" color="gray900">
                  내 포트폴리오 종목만
                </Text>
                <Text typography="caption" color="gray600">
                  보유 종목 관련 정보만 알림
                </Text>
              </div>
              <Switch
                checked={settings.portfolioOnly}
                onChange={() => handleToggle('portfolioOnly')}
              />
            </div>

            {/* Bullish 알림 */}
            <div css={settingItemStyle}>
              <Text typography="label1" color="gray900">
                긍정적 의견 (Bullish) 알림
              </Text>
              <Switch
                checked={settings.bullishAlerts}
                onChange={() => handleToggle('bullishAlerts')}
              />
            </div>

            {/* Bearish 알림 */}
            <div css={settingItemStyle}>
              <Text typography="label1" color="gray900">
                부정적 의견 (Bearish) 알림
              </Text>
              <Switch
                checked={settings.bearishAlerts}
                onChange={() => handleToggle('bearishAlerts')}
              />
            </div>
          </>
        )}

        <Button
          variant="primary"
          size="large"
          onClick={handleSave}
          css={saveButtonStyle}
        >
          저장하기
        </Button>
      </div>
    </BottomSheet>
  );
}

const containerStyle = css`
  padding: 20px;
`;

const settingItemStyle = css`
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
  border-bottom: 1px solid var(--color-gray200);
`;

const saveButtonStyle = css`
  width: 100%;
  margin-top: 24px;
`;
```

#### Epic 4: 통합 경험 (Integrated Experience)

```tsx
// US-4.1: 토스증권 포트폴리오 연동
// components/portfolio/PortfolioSyncButton.tsx

import { Button, Toast, useToast } from '@toss/tds-mobile';
import { css } from '@emotion/react';
import { useState } from 'react';

/**
 * User Story: US-4.1 토스증권 포트폴리오 연동
 *
 * Acceptance Criteria:
 * - 토스증권 OAuth 인증 완료
 * - 포트폴리오 자동 동기화 (매일 1회)
 * - 수동 동기화 버튼 제공
 * - 보유 종목 목록 표시
 */

export function PortfolioSyncButton() {
  const [isSyncing, setIsSyncing] = useState(false);
  const { showToast } = useToast();

  const handleSync = async () => {
    setIsSyncing(true);

    try {
      // API 호출: POST /api/v1/portfolio/sync
      const response = await fetch('/api/v1/portfolio/sync', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
      });

      const data = await response.json();

      showToast({
        message: `${data.stocks.length}개 종목을 동기화했어요`,
        type: 'success',
        duration: 3000,
      });
    } catch (error) {
      showToast({
        message: '동기화 중 문제가 발생했어요. 다시 시도해 주세요.',
        type: 'error',
        duration: 5000,
      });
    } finally {
      setIsSyncing(false);
    }
  };

  return (
    <>
      <Button
        variant="secondary"
        size="medium"
        onClick={handleSync}
        loading={isSyncing}
        disabled={isSyncing}
        css={buttonStyle}
      >
        {isSyncing ? '동기화 중...' : '포트폴리오 동기화'}
      </Button>
      <Toast />
    </>
  );
}

const buttonStyle = css`
  width: 100%;
`;
```

---

### 2. NFR-7: UX 요구사항 구현

#### NFR-7.1: Mobile First 디자인

```tsx
// styles/responsive.ts

/**
 * NFR-7.1: Mobile First 디자인
 *
 * - 모바일 우선 레이아웃
 * - 터치 친화적 인터페이스
 * - 반응형 디자인
 */

export const breakpoints = {
  mobile: 0,
  tablet: 768,
  desktop: 1024,
};

export const mediaQueries = {
  mobile: `@media (min-width: ${breakpoints.mobile}px)`,
  tablet: `@media (min-width: ${breakpoints.tablet}px)`,
  desktop: `@media (min-width: ${breakpoints.desktop}px)`,
};

// Mobile First Example
const responsiveCardStyle = css`
  /* Mobile (기본) */
  padding: 12px;
  font-size: 14px;

  /* Tablet */
  ${mediaQueries.tablet} {
    padding: 16px;
    font-size: 16px;
  }

  /* Desktop */
  ${mediaQueries.desktop} {
    padding: 20px;
    max-width: 800px;
    margin: 0 auto;
  }
`;
```

#### NFR-7.2: 터치 영역 최소 44x44px

```tsx
// components/common/TouchableButton.tsx

/**
 * NFR-7.2: 터치 영역 최소 44x44px
 *
 * Apple HIG & Google Material Design 가이드 준수
 */

const touchableButtonStyle = css`
  /* 최소 터치 영역 */
  min-width: 44px;
  min-height: 44px;
  padding: 12px 16px;

  /* 터치 피드백 */
  -webkit-tap-highlight-color: transparent;

  &:active {
    opacity: 0.7;
    transform: scale(0.98);
  }
`;
```

#### NFR-7.3: 제스처 기반 네비게이션

```tsx
// components/feed/SwipeablePostCard.tsx

import { useSwipeable } from 'react-swipeable';

/**
 * NFR-7.3: 제스처 기반 네비게이션
 *
 * - 좌우 스와이프: 북마크, 공유
 * - 위로 스와이프: 원문 보기
 */

export function SwipeablePostCard({ post }: { post: Post }) {
  const handlers = useSwipeable({
    onSwipedLeft: () => handleBookmark(post.id),
    onSwipedRight: () => handleShare(post),
    onSwipedUp: () => openOriginalUrl(post.originalUrl),
    trackMouse: true,
  });

  return (
    <div {...handlers} css={cardStyle}>
      <PostCard post={post} />
    </div>
  );
}
```

#### NFR-7.4: 접근성 (WCAG 2.1 Level AA)

```tsx
// components/common/AccessibleCard.tsx

/**
 * NFR-7.4: WCAG 2.1 Level AA 준수
 *
 * - 색상 대비 4.5:1 이상
 * - 키보드 네비게이션 지원
 * - 스크린 리더 지원
 */

export function AccessibleCard({ post }: { post: Post }) {
  return (
    <article
      role="article"
      tabIndex={0}
      aria-labelledby={`post-title-${post.id}`}
      aria-describedby={`post-summary-${post.id}`}
      onKeyDown={(e) => {
        if (e.key === 'Enter' || e.key === ' ') {
          handleCardClick(post.id);
        }
      }}
      css={accessibleCardStyle}
    >
      <h2 id={`post-title-${post.id}`} css={titleStyle}>
        {post.titleKo}
      </h2>

      <p id={`post-summary-${post.id}`} css={summaryStyle}>
        {post.summary}
      </p>

      {/* 감정 분석 - 스크린 리더용 */}
      <div
        role="status"
        aria-label={`감정 분석: ${post.sentiment.type} ${post.sentiment.percentage}퍼센트`}
      >
        <SentimentBadge sentiment={post.sentiment} />
      </div>
    </article>
  );
}

const accessibleCardStyle = css`
  /* 포커스 스타일 */
  &:focus {
    outline: 2px solid var(--color-primary);
    outline-offset: 2px;
  }

  /* 색상 대비 (WCAG AA) */
  color: var(--color-gray900); /* 대비 15.8:1 */
`;
```

---

### 3. NFR-6.3: 투자 조언 면책 조항 UI

```tsx
// components/common/DisclaimerBanner.tsx

import { Banner, Button, Text } from '@toss/tds-mobile';
import { css } from '@emotion/react';
import { useState } from 'react';

/**
 * NFR-6.3: 투자 조언 면책 조항
 *
 * - 모든 페이지 상단에 면책 조항 표시
 * - 사용자가 "확인" 클릭 시 숨김 (세션 유지)
 */

export function DisclaimerBanner() {
  const [isDismissed, setIsDismissed] = useState(() => {
    return sessionStorage.getItem('disclaimer_dismissed') === 'true';
  });

  const handleDismiss = () => {
    sessionStorage.setItem('disclaimer_dismissed', 'true');
    setIsDismissed(true);
  };

  if (isDismissed) return null;

  return (
    <Banner
      variant="warning"
      css={bannerStyle}
      role="alert"
      aria-live="polite"
    >
      <div css={contentStyle}>
        <Text typography="label2" color="gray900">
          ⚠️ 투자 유의사항
        </Text>
        <Text typography="caption" color="gray700" css={textStyle}>
          본 정보는 투자 조언이 아닙니다. 투자 결정은 본인 책임입니다.
        </Text>

        <Button
          variant="text"
          size="small"
          onClick={handleDismiss}
          css={buttonStyle}
        >
          확인
        </Button>
      </div>
    </Banner>
  );
}

const bannerStyle = css`
  position: sticky;
  top: 0;
  z-index: 200;
  background: #FFF3CD;
  border-bottom: 1px solid #FFD700;
`;

const contentStyle = css`
  padding: 12px 16px;
  display: flex;
  flex-direction: column;
  gap: 4px;
`;

const textStyle = css`
  line-height: 1.5;
`;

const buttonStyle = css`
  align-self: flex-end;
  margin-top: 8px;
  color: var(--color-primary);
`;
```

---

### 4. Plan 제한 UI (FR-7)

```tsx
// components/plan/PlanLimitModal.tsx

import { Modal, Button, Text } from '@toss/tds-mobile';
import { css } from '@emotion/react';

/**
 * FR-7: Plan 제한 UI
 *
 * Free Plan 일일 조회 한도 초과 시 표시
 */

interface PlanLimitModalProps {
  isOpen: boolean;
  onClose: () => void;
  remaining: number;
  limit: number;
}

export function PlanLimitModal({ isOpen, onClose, remaining, limit }: PlanLimitModalProps) {
  const isLimitReached = remaining === 0;

  return (
    <Modal isOpen={isOpen} onClose={onClose}>
      <div css={containerStyle}>
        <div css={iconStyle}>
          {isLimitReached ? '🚫' : '⚠️'}
        </div>

        <Text typography="h2" color="gray900" css={titleStyle}>
          {isLimitReached
            ? '오늘의 조회 한도를 모두 사용했어요'
            : `오늘 ${remaining}개 남았어요`}
        </Text>

        <Text typography="body2" color="gray700" css={descriptionStyle}>
          {isLimitReached
            ? `Free 플랜은 하루 ${limit}개 게시물까지 볼 수 있어요. Premium으로 업그레이드하시면 하루 50개까지 볼 수 있어요.`
            : `Free 플랜은 하루 ${limit}개 게시물까지 볼 수 있어요.`}
        </Text>

        <div css={buttonsStyle}>
          <Button
            variant="primary"
            size="large"
            onClick={() => window.location.href = '/pricing'}
            css={upgradeButtonStyle}
          >
            Premium 업그레이드 (₩4,900/월)
          </Button>

          {!isLimitReached && (
            <Button
              variant="secondary"
              size="medium"
              onClick={onClose}
            >
              닫기
            </Button>
          )}
        </div>
      </div>
    </Modal>
  );
}

const containerStyle = css`
  padding: 24px;
  text-align: center;
`;

const iconStyle = css`
  font-size: 48px;
  margin-bottom: 16px;
`;

const titleStyle = css`
  margin-bottom: 12px;
`;

const descriptionStyle = css`
  margin-bottom: 24px;
  line-height: 1.6;
`;

const buttonsStyle = css`
  display: flex;
  flex-direction: column;
  gap: 12px;
`;

const upgradeButtonStyle = css`
  width: 100%;
`;
```

---

### 5. 다음 단계

**완료된 문서**:
- ✅ 개발기획서_1_Frontend_Next.js_구조.md (PRD 요구사항 반영)
- ✅ 개발기획서_2_Backend_FastAPI_구조.md (PRD 요구사항 반영)
- ✅ 개발기획서_3_UIUX_TDS_Mobile_가이드.md (PRD 요구사항 반영)

**남은 작업**:
- ⏳ 개발기획서_4_AI_ML_파이프라인.md (PRD 요구사항 반영 예정)
- ⏳ 개발기획서_5_Infrastructure_배포.md (PRD 요구사항 반영 예정)
