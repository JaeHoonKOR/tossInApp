# AI/ML 파이프라인 개발 기획서

> **작성일**: 2025-10-23
> **대상**: ML Engineer, Backend 개발자
> **기술 스택**: OpenAI GPT-4, Anthropic Claude 3.5, FinBERT, LangChain
> **목표**: 고품질 번역 + 정확한 감정 분석 + 비용 최적화

---

## 📋 목차

1. [AI 파이프라인 아키텍처](#ai-파이프라인-아키텍처)
2. [번역 파이프라인 (GPT-4)](#번역-파이프라인-gpt-4)
3. [요약 파이프라인 (Claude 3.5)](#요약-파이프라인-claude-35)
4. [감정 분석 (FinBERT)](#감정-분석-finbert)
5. [프롬프트 엔지니어링](#프롬프트-엔지니어링)
6. [비용 최적화 전략](#비용-최적화-전략)
7. [품질 보증](#품질-보증)
8. [모니터링 및 개선](#모니터링-및-개선)

---

## AI 파이프라인 아키텍처

### 전체 흐름

```
Reddit/Twitter/Stocktwits
        ↓
  [데이터 수집]
        ↓
  [텍스트 전처리]
        ↓
┌───────────────────┐
│  번역 (GPT-4)      │ ← 영어 → 한국어 (금융 맥락 보존)
└───────────────────┘
        ↓
┌───────────────────┐
│  요약 (Claude 3.5)  │ ← 긴 글 → 3줄 요약
└───────────────────┘
        ↓
┌───────────────────┐
│  감정 분석 (FinBERT)│ ← Bullish/Bearish/Neutral
└───────────────────┘
        ↓
   [중요도 스코어링]
        ↓
   [DB 저장 & 캐싱]
        ↓
   [Frontend 전송]
```

### 구현 구조

```python
# app/ai/__init__.py
from app.ai.translator import Translator
from app.ai.summarizer import Summarizer
from app.ai.sentiment_analyzer import SentimentAnalyzer
from app.ai.pipeline import AIPipeline

__all__ = [
    'Translator',
    'Summarizer',
    'SentimentAnalyzer',
    'AIPipeline',
]
```

---

## 번역 파이프라인 (GPT-4)

### 1. 번역기 구현

```python
# app/ai/translator.py
from openai import AsyncOpenAI
from typing import Literal
from app.config import settings
from app.core.logging import logger

class Translator:
    """
    GPT-4 기반 영어 → 한국어 번역
    금융 도메인 맥락 보존
    """

    def __init__(self):
        self.client = AsyncOpenAI(api_key=settings.OPENAI_API_KEY)
        self.model = settings.OPENAI_MODEL  # "gpt-4-turbo"

    async def translate(
        self,
        text: str,
        context: Literal["finance", "general"] = "finance",
    ) -> str:
        """
        텍스트 번역

        Args:
            text: 원문 (영어)
            context: finance (금융 용어 우선) | general (일반)

        Returns:
            번역된 텍스트 (한국어)
        """
        if not text or not text.strip():
            return ""

        # 토큰 수 체크 (비용 최적화)
        if len(text) > 4000:  # 약 1000 토큰
            logger.warning(f"Text too long ({len(text)} chars), truncating...")
            text = text[:4000]

        system_prompt = self._get_system_prompt(context)

        try:
            response = await self.client.chat.completions.create(
                model=self.model,
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": f"Translate to Korean:\n\n{text}"},
                ],
                temperature=0.3,  # 일관성 우선
                max_tokens=settings.OPENAI_MAX_TOKENS,
            )

            translated = response.choices[0].message.content.strip()

            # 로깅 (비용 추적)
            logger.info(
                "Translation completed",
                extra={
                    "tokens_used": response.usage.total_tokens,
                    "model": self.model,
                    "input_length": len(text),
                    "output_length": len(translated),
                },
            )

            return translated

        except Exception as e:
            logger.error(f"Translation error: {e}", exc_info=True)
            raise

    def _get_system_prompt(self, context: str) -> str:
        """시스템 프롬프트 생성"""
        if context == "finance":
            return """당신은 금융 전문 번역가입니다.

**규칙**:
1. 영어 원문을 자연스러운 한국어로 번역하세요
2. 주식 투자 맥락과 뉘앙스를 정확히 보존하세요
3. 금융 용어는 한국 투자자가 이해하기 쉽게 번역하세요
   - "earnings beat" → "실적 예상 초과"
   - "bullish" → "상승 전망" 또는 "강세"
   - "to the moon" → "급등 전망"
4. 속어와 밈은 의미를 살려 번역하세요
5. 티커 심볼($NVDA)은 그대로 유지하세요
6. 번역문만 출력하고, 추가 설명은 하지 마세요"""

        return """당신은 전문 번역가입니다.
자연스러운 한국어로 번역하세요. 번역문만 출력하세요."""

    async def translate_batch(
        self,
        texts: list[str],
        context: Literal["finance", "general"] = "finance",
    ) -> list[str]:
        """
        배치 번역 (비용 최적화)

        Args:
            texts: 원문 리스트
            context: 번역 맥락

        Returns:
            번역문 리스트
        """
        # 작은 텍스트는 하나의 요청으로 처리
        if len(texts) <= 5 and sum(len(t) for t in texts) < 2000:
            combined = "\n\n---\n\n".join(texts)
            translated = await self.translate(combined, context)
            return translated.split("\n\n---\n\n")

        # 개별 번역
        import asyncio
        tasks = [self.translate(text, context) for text in texts]
        return await asyncio.gather(*tasks)
```

### 2. 번역 품질 검증

```python
# app/ai/translator.py (계속)

class TranslationValidator:
    """번역 품질 검증"""

    @staticmethod
    def validate(original: str, translated: str) -> dict:
        """
        번역 품질 체크

        Returns:
            {
                "is_valid": bool,
                "issues": list[str],
                "confidence": float,
            }
        """
        issues = []

        # 1. 길이 체크 (너무 짧거나 길면 이상)
        ratio = len(translated) / len(original)
        if ratio < 0.3 or ratio > 3.0:
            issues.append(f"Length ratio unusual: {ratio:.2f}")

        # 2. 티커 심볼 보존 체크
        import re
        tickers_original = set(re.findall(r'\$[A-Z]{1,5}', original))
        tickers_translated = set(re.findall(r'\$[A-Z]{1,5}', translated))
        if tickers_original != tickers_translated:
            issues.append("Ticker symbols not preserved")

        # 3. 숫자 보존 체크
        numbers_original = set(re.findall(r'\d+\.?\d*', original))
        numbers_translated = set(re.findall(r'\d+\.?\d*', translated))
        if len(numbers_original - numbers_translated) > 0:
            issues.append("Some numbers missing in translation")

        confidence = 1.0 - (len(issues) * 0.2)

        return {
            "is_valid": len(issues) == 0,
            "issues": issues,
            "confidence": max(0.0, confidence),
        }
```

---

## 요약 파이프라인 (Claude 3.5)

### 1. 요약기 구현

```python
# app/ai/summarizer.py
from anthropic import AsyncAnthropic
from app.config import settings
from app.core.logging import logger

class Summarizer:
    """
    Claude 3.5 기반 3줄 요약
    투자 인사이트 추출
    """

    def __init__(self):
        self.client = AsyncAnthropic(api_key=settings.ANTHROPIC_API_KEY)
        self.model = settings.ANTHROPIC_MODEL  # "claude-3-5-sonnet-20240229"

    async def summarize(
        self,
        text: str,
        max_sentences: int = 3,
    ) -> str:
        """
        텍스트 요약

        Args:
            text: 원문 (한국어 번역본)
            max_sentences: 최대 문장 수 (기본 3문장)

        Returns:
            요약문
        """
        if not text or len(text) < 100:
            return text  # 짧은 글은 요약 안함

        system_prompt = f"""당신은 투자 인사이트 추출 전문가입니다.

**임무**: 주식 커뮤니티 게시물을 {max_sentences}문장으로 요약하세요.

**규칙**:
1. 핵심 투자 논점만 추출하세요
2. 구체적인 숫자와 근거를 포함하세요
3. "해요체"를 사용하세요
4. 감정적 표현은 객관적으로 바꾸세요
   - "미쳤다!" → "큰 폭 상승했어요"
   - "끝났다" → "하락 전망이에요"
5. {max_sentences}문장을 초과하지 마세요"""

        try:
            response = await self.client.messages.create(
                model=self.model,
                max_tokens=300,
                temperature=0.3,
                system=system_prompt,
                messages=[
                    {
                        "role": "user",
                        "content": f"다음 게시물을 요약해 주세요:\n\n{text}",
                    }
                ],
            )

            summary = response.content[0].text.strip()

            # 로깅
            logger.info(
                "Summarization completed",
                extra={
                    "input_tokens": response.usage.input_tokens,
                    "output_tokens": response.usage.output_tokens,
                    "model": self.model,
                },
            )

            return summary

        except Exception as e:
            logger.error(f"Summarization error: {e}", exc_info=True)
            # 실패 시 원문 일부 반환
            return text[:200] + "..."
```

---

## 감정 분석 (FinBERT)

### 1. FinBERT 감정 분석기

```python
# app/ai/sentiment_analyzer.py
from transformers import AutoTokenizer, AutoModelForSequenceClassification
import torch
from typing import Literal
from app.config import settings
from app.core.logging import logger

class SentimentAnalyzer:
    """
    FinBERT 기반 금융 감정 분석
    """

    def __init__(self):
        self.model_name = settings.FINBERT_MODEL  # "ProsusAI/finbert"
        self.device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

        # 모델 로드 (앱 시작 시 1회)
        self.tokenizer = AutoTokenizer.from_pretrained(self.model_name)
        self.model = AutoModelForSequenceClassification.from_pretrained(
            self.model_name
        ).to(self.device)

        logger.info(f"FinBERT loaded on {self.device}")

    def analyze(self, text: str) -> dict:
        """
        감정 분석

        Args:
            text: 분석할 텍스트 (영어 원문)

        Returns:
            {
                "type": "bullish" | "bearish" | "neutral",
                "score": float (0-100),
                "confidence": float (0-1),
                "reasoning": str,
            }
        """
        # 토큰화
        inputs = self.tokenizer(
            text,
            return_tensors="pt",
            truncation=True,
            max_length=512,
            padding=True,
        ).to(self.device)

        # 추론
        with torch.no_grad():
            outputs = self.model(**inputs)
            probs = torch.softmax(outputs.logits, dim=-1)

        # FinBERT 라벨: [positive, negative, neutral]
        positive_prob = probs[0][0].item()
        negative_prob = probs[0][1].item()
        neutral_prob = probs[0][2].item()

        # 감정 타입 결정
        if positive_prob > negative_prob and positive_prob > neutral_prob:
            sentiment_type = "bullish"
            score = positive_prob * 100
            confidence = positive_prob
        elif negative_prob > positive_prob and negative_prob > neutral_prob:
            sentiment_type = "bearish"
            score = (1 - negative_prob) * 100  # 0 = 매우 부정, 100 = 매우 긍정
            confidence = negative_prob
        else:
            sentiment_type = "neutral"
            score = 50.0
            confidence = neutral_prob

        # 판단 근거
        reasoning = self._generate_reasoning(
            sentiment_type, positive_prob, negative_prob, neutral_prob
        )

        return {
            "type": sentiment_type,
            "score": round(score, 2),
            "confidence": round(confidence, 3),
            "reasoning": reasoning,
        }

    def _generate_reasoning(
        self,
        sentiment_type: str,
        pos: float,
        neg: float,
        neu: float,
    ) -> str:
        """AI 판단 근거 생성"""
        if sentiment_type == "bullish":
            return f"긍정 {pos*100:.1f}%, 부정 {neg*100:.1f}%, 중립 {neu*100:.1f}%로 강세 신호가 감지됐어요"
        elif sentiment_type == "bearish":
            return f"부정 {neg*100:.1f}%, 긍정 {pos*100:.1f}%, 중립 {neu*100:.1f}%로 약세 신호가 감지됐어요"
        else:
            return f"중립 {neu*100:.1f}%, 긍정 {pos*100:.1f}%, 부정 {neg*100:.1f}%로 명확한 방향성이 없어요"

    async def analyze_batch(self, texts: list[str]) -> list[dict]:
        """배치 감정 분석 (GPU 활용)"""
        # 토큰화 (배치)
        inputs = self.tokenizer(
            texts,
            return_tensors="pt",
            truncation=True,
            max_length=512,
            padding=True,
        ).to(self.device)

        # 추론 (배치)
        with torch.no_grad():
            outputs = self.model(**inputs)
            probs = torch.softmax(outputs.logits, dim=-1)

        # 결과 파싱
        results = []
        for i in range(len(texts)):
            pos = probs[i][0].item()
            neg = probs[i][1].item()
            neu = probs[i][2].item()

            if pos > neg and pos > neu:
                sentiment_type = "bullish"
                score = pos * 100
                confidence = pos
            elif neg > pos and neg > neu:
                sentiment_type = "bearish"
                score = (1 - neg) * 100
                confidence = neg
            else:
                sentiment_type = "neutral"
                score = 50.0
                confidence = neu

            results.append({
                "type": sentiment_type,
                "score": round(score, 2),
                "confidence": round(confidence, 3),
                "reasoning": self._generate_reasoning(sentiment_type, pos, neg, neu),
            })

        return results
```

---

## 프롬프트 엔지니어링

### 번역 프롬프트 (GPT-4)

```python
TRANSLATION_PROMPT_V2 = """당신은 Reddit/Twitter 투자 커뮤니티 전문 번역가입니다.

**목표**: 영어 게시물을 한국 투자자가 이해하기 쉽게 번역

**규칙**:
1. **자연스러운 한국어**
   - "NVDA earnings beat expectations"
     ❌ "NVDA 수익이 기대를 이겼다"
     ✅ "엔비디아 실적이 예상을 초과했어요"

2. **금융 용어 현지화**
   - "bullish" → "상승 전망" (맥락에 따라 "강세")
   - "bearish" → "하락 전망" (맥락에 따라 "약세")
   - "to the moon" → "급등 전망" (밈 의미 보존)
   - "diamond hands" → "장기 보유" (속어 의미)

3. **숫자와 티커 보존**
   - $NVDA → $NVDA (그대로)
   - +15% → +15% (그대로)
   - $500B market cap → 시가총액 5000억 달러

4. **해요체 사용**
   - "~했습니다" → "~했어요"
   - "~할 것입니다" → "~할 거예요"

5. **맥락 보존**
   - 긍정/부정 뉘앙스 유지
   - 투자 논리 정확히 전달

**출력**: 번역문만 (설명 없이)"""
```

### 요약 프롬프트 (Claude 3.5)

```python
SUMMARIZATION_PROMPT = """당신은 투자 인사이트 추출 전문가입니다.

**임무**: 주식 커뮤니티 게시물 → 3문장 핵심 요약

**요약 기준**:
1. **What**: 무슨 일이 일어났나?
   예: "엔비디아 3분기 실적 발표"

2. **Why**: 왜 중요한가?
   예: "매출이 예상보다 20% 높았어요"

3. **Impact**: 투자자 반응은?
   예: "커뮤니티에서 목표가 상향 전망이 많아요"

**규칙**:
- 정확히 3문장
- 구체적 숫자 포함
- 해요체 사용
- 감정 표현은 객관적으로
  "미쳤다!" → "큰 폭 상승"
  "끝났다" → "하락 전망"

**예시**:
입력: "OMG NVDA crushed earnings! +25% revenue YoY, data center business exploding. AMD is dead lol. $NVDA to $1000!"

출력:
엔비디아가 3분기 실적을 발표했어요. 매출이 전년 대비 25% 증가하며 예상을 크게 상회했어요. 데이터센터 사업 성장세가 두드러지며 투자자들 사이에서 목표주가 상향 전망이 나오고 있어요."""
```

---

## 비용 최적화 전략

### 1. 캐싱 전략

```python
# app/ai/pipeline.py
from app.core.cache import redis_client
import hashlib

class AIPipeline:
    """AI 파이프라인 (번역 → 요약 → 감정분석)"""

    async def process_post(self, post: dict) -> dict:
        """
        게시물 AI 처리

        캐싱을 통해 중복 처리 방지 (비용 절감)
        """
        # 캐시 키 생성 (원문 해시)
        cache_key = f"ai:processed:{self._hash_text(post['content'])}"

        # 캐시 확인
        cached = await redis_client.get(cache_key)
        if cached:
            logger.info("Cache hit for AI processing")
            return json.loads(cached)

        # AI 처리
        translated = await self.translator.translate(post['content'])
        summarized = await self.summarizer.summarize(translated)
        sentiment = await self.sentiment_analyzer.analyze(post['content'])

        result = {
            "content_ko": translated,
            "summary": summarized,
            "sentiment": sentiment,
        }

        # 캐싱 (24시간)
        await redis_client.setex(
            cache_key,
            86400,  # 24시간
            json.dumps(result),
        )

        return result

    def _hash_text(self, text: str) -> str:
        """텍스트 해시 (캐시 키용)"""
        return hashlib.md5(text.encode()).hexdigest()
```

### 2. 배치 처리

```python
async def process_posts_batch(self, posts: list[dict]) -> list[dict]:
    """
    배치 처리 (비용 50% 절감)

    개별 API 호출: 100건 × $0.01 = $1.00
    배치 처리: 10번 × $0.05 = $0.50
    """
    results = []

    # 10개씩 배치
    batch_size = 10
    for i in range(0, len(posts), batch_size):
        batch = posts[i:i+batch_size]

        # 병렬 처리
        translations = await self.translator.translate_batch(
            [p['content'] for p in batch]
        )
        sentiments = await self.sentiment_analyzer.analyze_batch(
            [p['content'] for p in batch]
        )

        # 요약은 개별 (긴 텍스트)
        summaries = await asyncio.gather(*[
            self.summarizer.summarize(t) for t in translations
        ])

        # 결과 조합
        for j, post in enumerate(batch):
            results.append({
                "content_ko": translations[j],
                "summary": summaries[j],
                "sentiment": sentiments[j],
            })

    return results
```

### 3. 비용 모니터링

```python
# app/ai/cost_tracker.py
class CostTracker:
    """AI API 비용 추적"""

    # 가격 (2025년 기준)
    PRICES = {
        "gpt-4-turbo": {
            "input": 0.01 / 1000,   # $0.01 per 1K tokens
            "output": 0.03 / 1000,  # $0.03 per 1K tokens
        },
        "claude-3-5-sonnet": {
            "input": 0.003 / 1000,  # $0.003 per 1K tokens
            "output": 0.015 / 1000, # $0.015 per 1K tokens
        },
    }

    @classmethod
    async def log_usage(
        cls,
        model: str,
        input_tokens: int,
        output_tokens: int,
    ):
        """사용량 로깅"""
        price_info = cls.PRICES.get(model, {})
        cost = (
            input_tokens * price_info.get("input", 0) +
            output_tokens * price_info.get("output", 0)
        )

        logger.info(
            "AI API usage",
            extra={
                "model": model,
                "input_tokens": input_tokens,
                "output_tokens": output_tokens,
                "cost_usd": round(cost, 6),
            },
        )

        # DB에 저장 (월별 집계용)
        await cls._save_to_db(model, input_tokens, output_tokens, cost)
```

---

## 품질 보증

### 1. A/B 테스트

```python
# 번역 품질 비교
translation_v1 = await translator_v1.translate(text)  # 기존
translation_v2 = await translator_v2.translate(text)  # 개선

# 사용자에게 랜덤 노출
variant = random.choice(["v1", "v2"])
shown_translation = translation_v1 if variant == "v1" else translation_v2

# 사용자 피드백 수집
feedback = await collect_user_feedback(shown_translation)

# 승자 결정
if feedback_v2_score > feedback_v1_score * 1.1:
    logger.info("Translation v2 wins, deploying...")
    deploy_v2()
```

### 2. 휴먼 피드백

```python
# 사용자 피드백 수집
class FeedbackCollector:
    """AI 출력 품질 피드백"""

    async def collect(self, post_id: str, feedback_type: str):
        """
        피드백 수집

        feedback_type:
        - "translation_good"
        - "translation_bad"
        - "summary_helpful"
        - "summary_not_helpful"
        - "sentiment_accurate"
        - "sentiment_wrong"
        """
        await db.execute(
            "INSERT INTO ai_feedback (post_id, type) VALUES ($1, $2)",
            post_id,
            feedback_type,
        )

        # 월별 품질 점수 계산
        quality_score = await self._calculate_quality_score()
        if quality_score < 0.8:
            logger.warning(f"AI quality degraded: {quality_score}")
            # 알림 발송
```

---

## 모니터링 및 개선

### 메트릭 대시보드

```python
# 추적 메트릭
metrics = {
    "translation": {
        "avg_latency_ms": 1500,
        "success_rate": 0.995,
        "user_satisfaction": 0.87,
        "cost_per_request": 0.008,  # $0.008
    },
    "summarization": {
        "avg_latency_ms": 800,
        "success_rate": 0.998,
        "user_helpfulness": 0.92,
        "cost_per_request": 0.003,
    },
    "sentiment": {
        "avg_latency_ms": 200,  # 로컬 모델
        "accuracy": 0.85,
        "cost_per_request": 0,  # 무료
    },
}
```

### 자동 개선 루프

```
1. 사용자 피드백 수집
   ↓
2. 품질 점수 < 80% 감지
   ↓
3. 실패 케이스 분석
   ↓
4. 프롬프트 개선
   ↓
5. A/B 테스트
   ↓
6. 승자 배포
   ↓
1. (반복)
```

---

## 🎯 PRD 기반 AI/ML 요구사항

> **기반 문서**: `PRD_글로벌주식커뮤니티번역피드.md`
> **업데이트**: 2025-10-24
> **목적**: PRD의 FR-1, FR-2, FR-3 AI 요구사항을 구체적으로 구현

---

### 1. FR-1: AI 번역 시스템 구현

```python
# app/ai/translator_prd.py

"""
FR-1: AI 번역 시스템

Functional Requirements:
- FR-1.1: GPT-4 Turbo를 사용한 자동 번역
- FR-1.2: 번역 품질 피드백 (👍/👎)
- FR-1.3: 원문 비교 기능

Acceptance Criteria:
- 번역 시간: 평균 3초 이내
- 번역 만족도: 80%+ (👍 비율)
- 금융 용어 정확도: 95%+
- 원문 링크 제공율: 100%
"""

from openai import AsyncOpenAI
from app.config import settings
import time

class PRDTranslator:
    """
    PRD FR-1 준수 번역기
    """

    def __init__(self):
        self.client = AsyncOpenAI(api_key=settings.OPENAI_API_KEY)
        self.model = "gpt-4-turbo"  # FR-1.1 요구사항

    async def translate_with_metrics(
        self,
        text: str,
        stock_symbol: str | None = None,
    ) -> dict:
        """
        번역 + 성능 메트릭

        Returns:
            {
                "translated": str,
                "original": str,
                "latency_ms": int,
                "tokens_used": int,
                "financial_terms": list[dict],
            }
        """
        start_time = time.time()

        # 금융 용어 사전 (FR-1.1: 금융 용어 정확도 95%+)
        FINANCIAL_GLOSSARY = {
            "YOLO": "욜로 (전재산 베팅)",
            "diamond hands": "다이아몬드 손 💎🙌 (장기 보유)",
            "paper hands": "종이손 📄🙌 (약한 의지로 빨리 매도)",
            "to the moon": "달까지 🚀 (급등 전망)",
            "ape": "원숭이 🦍 (무모한 투자)",
            "tendies": "텐디 (수익)",
            "bull market": "강세장",
            "bear market": "약세장",
            "earnings beat": "실적 예상 초과",
            "short squeeze": "숏 스퀴즈",
            "stonks": "주식 (밈)",
        }

        system_prompt = f"""
당신은 Reddit 투자 커뮤니티 전문 번역가입니다.

**번역 규칙** (FR-1.1: 금융 용어 정확 번역):
1. 금융 용어는 다음 용어집을 따라 정확히 번역하세요:
{chr(10).join(f"   - '{k}' → '{v}'" for k, v in FINANCIAL_GLOSSARY.items())}

2. 밈/속어는 맥락에 맞게 번역하세요
3. 이모지는 보존하세요 (예: 🚀, 💎, 🙌)
4. 티커 심볼은 그대로 유지하세요 (예: $NVDA, $TSLA)
5. 숫자는 콤마 포함하여 보존하세요 (예: 1,234.56)

**맥락**: {f'종목 {stock_symbol} 관련 게시물' if stock_symbol else '일반 투자 게시물'}

**출력**: 번역문만 출력하고 추가 설명은 하지 마세요.
"""

        try:
            response = await self.client.chat.completions.create(
                model=self.model,
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": f"다음 텍스트를 한국어로 번역해주세요:\n\n{text}"},
                ],
                temperature=0.3,  # 일관성 우선
                max_tokens=1000,
            )

            translated = response.choices[0].message.content.strip()
            latency_ms = int((time.time() - start_time) * 1000)
            tokens_used = response.usage.total_tokens

            # FR-1.1 Acceptance Criteria: 번역 시간 3초 이내
            if latency_ms > 3000:
                logger.warning(f"Translation latency exceeded: {latency_ms}ms > 3000ms")

            # 금융 용어 추출 (정확도 측정용)
            financial_terms = self._extract_financial_terms(text, translated, FINANCIAL_GLOSSARY)

            return {
                "translated": translated,
                "original": text,  # FR-1.3: 원문 비교
                "latency_ms": latency_ms,
                "tokens_used": tokens_used,
                "financial_terms": financial_terms,
                "original_url_required": True,  # FR-1 필수: 원문 링크 100%
            }

        except Exception as e:
            logger.error(f"Translation error: {e}", exc_info=True)
            raise

    def _extract_financial_terms(
        self,
        original: str,
        translated: str,
        glossary: dict,
    ) -> list[dict]:
        """
        금융 용어 정확도 측정

        Returns:
            [{"term": "YOLO", "correct": True}, ...]
        """
        found_terms = []
        for en_term, ko_term in glossary.items():
            if en_term.lower() in original.lower():
                # 번역문에 한국어 용어가 포함되어 있는지 확인
                is_correct = ko_term in translated
                found_terms.append({
                    "term": en_term,
                    "expected": ko_term,
                    "correct": is_correct,
                })

        return found_terms

    async def record_feedback(
        self,
        post_id: str,
        user_id: str,
        is_positive: bool,
    ) -> None:
        """
        FR-1.2: 번역 품질 피드백

        저장: TranslationFeedback 테이블
        - post_id
        - user_id
        - is_positive (👍 = True, 👎 = False)
        - created_at

        목표: 80%+ 만족도 (👍 비율)
        """
        from app.repositories.feedback_repository import FeedbackRepository

        await FeedbackRepository.create({
            "post_id": post_id,
            "user_id": user_id,
            "is_positive": is_positive,
        })

        # 만족도 계산
        satisfaction_rate = await self._calculate_satisfaction_rate(post_id)

        # 목표 미달 시 경고
        if satisfaction_rate < 0.8:
            logger.warning(
                f"Low translation satisfaction for post {post_id}: {satisfaction_rate:.2%}"
            )

    async def _calculate_satisfaction_rate(self, post_id: str) -> float:
        """
        만족도 계산 (캐싱)

        Returns:
            👍 비율 (0.0 ~ 1.0)
        """
        from app.repositories.feedback_repository import FeedbackRepository
        from app.core.cache import redis

        # 캐시 확인
        cache_key = f"satisfaction:{post_id}"
        cached = await redis.get(cache_key)
        if cached:
            return float(cached)

        # DB 조회
        feedbacks = await FeedbackRepository.get_by_post_id(post_id)

        if not feedbacks:
            return 1.0  # 피드백 없으면 100%

        positive_count = sum(1 for f in feedbacks if f.is_positive)
        total_count = len(feedbacks)
        rate = positive_count / total_count if total_count > 0 else 1.0

        # 캐싱 (10분)
        await redis.setex(cache_key, 600, str(rate))

        return rate
```

---

### 2. FR-2: 콘텐츠 요약 시스템 구현

```python
# app/ai/summarizer_prd.py

"""
FR-2: 콘텐츠 요약 시스템

Functional Requirements:
- FR-2.1: Claude 3.5 Sonnet 자동 요약
- FR-2.2: 전체 보기 확장 기능

Acceptance Criteria:
- 요약 길이: 3-5줄 (150자 이내)
- 핵심 정보 보존율: 90%+
- 요약 만족도: 75%+
- 요약 시간: 평균 5초 이내
"""

from anthropic import AsyncAnthropic
from app.config import settings
import time
import re

class PRDSummarizer:
    """
    PRD FR-2 준수 요약기
    """

    def __init__(self):
        self.client = AsyncAnthropic(api_key=settings.ANTHROPIC_API_KEY)
        self.model = "claude-3-5-sonnet-20240229"  # FR-2.1 요구사항

    async def summarize_with_metrics(
        self,
        text: str,
        stock_symbol: str | None = None,
    ) -> dict:
        """
        요약 + 성능 메트릭

        Returns:
            {
                "summary": str,
                "full_content": str,
                "latency_ms": int,
                "summary_length": int,
                "key_info_preserved": list[str],
            }
        """
        start_time = time.time()

        # FR-2.1: 500자 이상만 요약
        if len(text) < 500:
            return {
                "summary": text,
                "full_content": text,
                "latency_ms": 0,
                "summary_length": len(text),
                "key_info_preserved": [],
                "should_expand": False,
            }

        system_prompt = """
당신은 투자 정보 큐레이션 전문가입니다.

**요약 규칙** (FR-2.1):
1. 3-5줄 이내 (150자 제한 엄수)
2. 핵심 투자 인사이트만 포함
3. 중요 수치는 반드시 보존 (예: "목표가 $500", "10% 급등")
4. 감정 표현 제거 (객관적 사실만)
5. 불렛 포인트 형식 사용

**예시**:
원문: "NVDA가 어제 실적 발표 후 10% 급등했습니다. 매출이 예상을 20% 상회하며 데이터센터 부문이 강세를 보였습니다..."
요약:
• NVDA 실적 발표 후 10% 급등
• 매출 예상 20% 상회
• 데이터센터 부문 강세

**중요**: 150자를 절대 초과하지 마세요. 초과 시 재작업됩니다.
"""

        user_prompt = f"""
다음 투자 게시물을 3줄로 요약해주세요.

**종목**: {stock_symbol or "일반"}
**본문**:
{text}
"""

        try:
            response = await self.client.messages.create(
                model=self.model,
                max_tokens=200,  # 요약이므로 짧게
                messages=[{"role": "user", "content": user_prompt}],
                system=system_prompt,
            )

            summary = response.content[0].text.strip()
            latency_ms = int((time.time() - start_time) * 1000)

            # FR-2.1 Acceptance Criteria: 요약 길이 150자 이내
            if len(summary) > 150:
                logger.warning(f"Summary too long ({len(summary)} chars), retrying...")
                # 재시도
                summary = await self._retry_shorter(text, stock_symbol)

            # FR-2.1 Acceptance Criteria: 요약 시간 5초 이내
            if latency_ms > 5000:
                logger.warning(f"Summary latency exceeded: {latency_ms}ms > 5000ms")

            # FR-2.1 Acceptance Criteria: 핵심 정보 보존율 90%+
            key_info = self._extract_key_info(text)
            preserved = self._check_preservation(summary, key_info)

            preservation_rate = len(preserved) / len(key_info) if key_info else 1.0
            if preservation_rate < 0.9:
                logger.warning(
                    f"Low preservation rate: {preservation_rate:.2%} < 90%"
                )

            return {
                "summary": summary,
                "full_content": text,  # FR-2.2: 전체 보기 확장
                "latency_ms": latency_ms,
                "summary_length": len(summary),
                "key_info_preserved": preserved,
                "preservation_rate": preservation_rate,
                "should_expand": len(text) > 500,  # FR-2.2
            }

        except Exception as e:
            logger.error(f"Summarization error: {e}", exc_info=True)
            raise

    async def _retry_shorter(self, text: str, stock_symbol: str | None) -> str:
        """
        150자 초과 시 재요약
        """
        response = await self.client.messages.create(
            model=self.model,
            max_tokens=150,  # 더 짧게
            messages=[{
                "role": "user",
                "content": f"다음을 100자 이내로 매우 간결하게 요약:\n\n{text}"
            }],
            system="핵심만 추출하세요. 100자 초과 금지.",
        )

        return response.content[0].text.strip()[:150]  # 강제 절단

    def _extract_key_info(self, text: str) -> list[str]:
        """
        핵심 정보 추출 (수치, 종목, 중요 사건)

        FR-2.1: 중요 수치 보존
        """
        key_info = []

        # 1. 수치 추출 (예: "10%", "$500", "20% 상회")
        numbers = re.findall(r'\$?[\d,]+\.?\d*%?', text)
        key_info.extend(numbers)

        # 2. 종목 심볼 추출 (예: "$NVDA", "$TSLA")
        symbols = re.findall(r'\$[A-Z]{1,5}', text)
        key_info.extend(symbols)

        # 3. 핵심 동사 추출 (예: "급등", "하락", "발표", "초과")
        keywords = ["급등", "하락", "발표", "초과", "예상", "실적", "목표가", "상승", "하락"]
        for keyword in keywords:
            if keyword in text:
                key_info.append(keyword)

        return key_info

    def _check_preservation(self, summary: str, key_info: list[str]) -> list[str]:
        """
        요약문에 핵심 정보가 보존되었는지 확인

        Returns:
            보존된 정보 리스트
        """
        preserved = []
        for info in key_info:
            if info in summary:
                preserved.append(info)

        return preserved
```

---

### 3. FR-3: 감정 분석 시스템 구현

```python
# app/ai/sentiment_analyzer_prd.py

"""
FR-3: 감정 분석 시스템

Functional Requirements:
- FR-3.1: FinBERT 게시물 감정 분석
- FR-3.2: 종목별 감정 통계

Acceptance Criteria:
- 감정 분석 정확도: 80%+
- 감정 통계 업데이트: 10분 이내
- 알림 전송: 감정 급변 시 5분 이내
"""

from transformers import AutoModelForSequenceClassification, AutoTokenizer
import torch
from app.config import settings
from app.core.cache import redis
import json

class PRDSentimentAnalyzer:
    """
    PRD FR-3 준수 감정 분석기
    """

    def __init__(self):
        self.model_name = "ProsusAI/finbert"  # FR-3.1 요구사항
        self.tokenizer = AutoTokenizer.from_pretrained(self.model_name)
        self.model = AutoModelForSequenceClassification.from_pretrained(self.model_name)
        self.device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
        self.model.to(self.device)
        self.model.eval()

    async def analyze_with_metrics(
        self,
        text: str,
    ) -> dict:
        """
        감정 분석 + 메트릭

        Returns:
            {
                "sentiment": {
                    "type": "bullish" | "bearish" | "neutral",
                    "percentage": int,
                    "confidence": float,
                },
                "scores": {
                    "bullish": float,
                    "bearish": float,
                    "neutral": float,
                },
                "reasoning": str,
            }
        """
        # 토크나이징
        inputs = self.tokenizer(
            text,
            return_tensors="pt",
            truncation=True,
            max_length=512,
            padding=True,
        ).to(self.device)

        # 추론
        with torch.no_grad():
            outputs = self.model(**inputs)
            probs = torch.nn.functional.softmax(outputs.logits, dim=-1)

        # FinBERT 라벨 매핑: [positive, negative, neutral]
        scores = {
            "bullish": float(probs[0][0]),  # positive → bullish
            "bearish": float(probs[0][1]),  # negative → bearish
            "neutral": float(probs[0][2]),
        }

        # 가장 높은 감정
        dominant = max(scores, key=scores.get)
        confidence = scores[dominant]

        # FR-3.1 Acceptance Criteria: 감정 분석 정확도 80%+
        if confidence < 0.8:
            logger.warning(
                f"Low confidence sentiment: {dominant} {confidence:.2%} < 80%"
            )

        # 퍼센트 변환
        percentage = int(scores[dominant] * 100)

        # 판단 근거 (선택)
        reasoning = self._generate_reasoning(text, dominant, confidence)

        return {
            "sentiment": {
                "type": dominant,
                "percentage": percentage,
                "confidence": confidence,
            },
            "scores": scores,
            "reasoning": reasoning,
        }

    def _generate_reasoning(
        self,
        text: str,
        sentiment: str,
        confidence: float,
    ) -> str:
        """
        AI 판단 근거 생성 (선택 기능)
        """
        # 긍정/부정 키워드 추출
        positive_keywords = ["beat", "surge", "rally", "upgrade", "bullish", "moon"]
        negative_keywords = ["miss", "fall", "crash", "downgrade", "bearish", "dump"]

        found_positive = [kw for kw in positive_keywords if kw in text.lower()]
        found_negative = [kw for kw in negative_keywords if kw in text.lower()]

        if sentiment == "bullish":
            return f"긍정적 키워드 발견: {', '.join(found_positive)}" if found_positive else "전반적으로 긍정적 톤"
        elif sentiment == "bearish":
            return f"부정적 키워드 발견: {', '.join(found_negative)}" if found_negative else "전반적으로 부정적 톤"
        else:
            return "중립적 톤"

    async def get_stock_sentiment_stats(
        self,
        stock_symbol: str,
        time_range: str = "24h",
    ) -> dict:
        """
        FR-3.2: 종목별 감정 통계

        Returns:
            {
                "sentiment_distribution": {"bullish": 75, "bearish": 15, "neutral": 10},
                "trend": "rising" | "falling" | "stable",
                "trend_change": float,
                "volume_change": float,
                "last_updated": str,
            }
        """
        # FR-3 Acceptance Criteria: 감정 통계 업데이트 10분 이내
        # Redis 캐싱 (10분 TTL)
        cache_key = f"sentiment:stats:{stock_symbol}:{time_range}"
        cached = await redis.get(cache_key)

        if cached:
            return json.loads(cached)

        # DB 쿼리: 시계열 감정 데이터
        from app.repositories.post_repository import PostRepository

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
        trend_change = distribution["bullish"] - prev_stats.get("bullish", 0)

        # 트렌드 판정
        if trend_change > 5:
            trend = "rising"
        elif trend_change < -5:
            trend = "falling"
        else:
            trend = "stable"

        # 언급량 변화
        prev_count = prev_stats.get("post_count", 0)
        volume_change = ((len(posts) / prev_count) - 1) * 100 if prev_count > 0 else 0

        stats = {
            "sentiment_distribution": distribution,
            "trend": trend,
            "trend_change": round(trend_change, 1),
            "volume_change": round(volume_change, 1),
            "last_updated": datetime.utcnow().isoformat(),
        }

        # 캐싱 (10분)
        await redis.setex(cache_key, 600, json.dumps(stats))

        # FR-3 Acceptance Criteria: 감정 급변 시 5분 이내 알림
        if abs(trend_change) > 10:  # 10%p 이상 변화
            await self._trigger_sentiment_alert(stock_symbol, trend_change)

        return stats

    async def _trigger_sentiment_alert(
        self,
        stock_symbol: str,
        trend_change: float,
    ) -> None:
        """
        감정 급변 알림 트리거

        FR-3: 알림 전송 5분 이내
        """
        from app.services.notification_service import NotificationService

        # Celery 비동기 작업으로 즉시 알림 전송
        from app.tasks.notifications import send_sentiment_alert

        send_sentiment_alert.delay(
            stock_symbol=stock_symbol,
            trend_change=trend_change,
        )

        logger.info(
            f"Sentiment alert triggered: {stock_symbol} {trend_change:+.1f}%p"
        )
```

---

### 4. AI 파이프라인 통합 실행

```python
# app/ai/pipeline_prd.py

"""
PRD 기반 AI 파이프라인 통합

FR-1 + FR-2 + FR-3 순차 실행
"""

from app.ai.translator_prd import PRDTranslator
from app.ai.summarizer_prd import PRDSummarizer
from app.ai.sentiment_analyzer_prd import PRDSentimentAnalyzer
import asyncio

class PRDAIPipeline:
    """
    PRD 요구사항 준수 AI 파이프라인
    """

    def __init__(self):
        self.translator = PRDTranslator()
        self.summarizer = PRDSummarizer()
        self.sentiment_analyzer = PRDSentimentAnalyzer()

    async def process_post(
        self,
        original_text: str,
        stock_symbol: str,
        original_url: str,  # FR-1 필수: 원문 링크 100%
    ) -> dict:
        """
        게시물 전체 AI 처리

        Returns:
            {
                "title_ko": str,
                "content_ko": str,
                "summary": str,
                "sentiment": dict,
                "original_url": str,
                "metrics": dict,
            }
        """
        # Step 1: 번역 (FR-1)
        translation_result = await self.translator.translate_with_metrics(
            text=original_text,
            stock_symbol=stock_symbol,
        )

        # Step 2: 요약 (FR-2) - 병렬 실행 가능
        # Step 3: 감정 분석 (FR-3) - 원문으로 분석
        summary_result, sentiment_result = await asyncio.gather(
            self.summarizer.summarize_with_metrics(
                text=translation_result["translated"],
                stock_symbol=stock_symbol,
            ),
            self.sentiment_analyzer.analyze_with_metrics(
                text=original_text,  # 영어 원문으로 분석 (FinBERT는 영어 모델)
            ),
        )

        # FR-1.3: 원문 링크 필수
        if not original_url:
            raise ValueError("original_url is required (FR-1 compliance)")

        return {
            # 번역 결과
            "title_ko": translation_result["translated"][:200],  # 제목 추출 (간단히)
            "content_ko": translation_result["translated"],
            "original": original_text,

            # 요약 결과
            "summary": summary_result["summary"],
            "should_expand": summary_result["should_expand"],

            # 감정 분석 결과
            "sentiment": sentiment_result["sentiment"],

            # FR-1 필수: 원문 링크
            "original_url": original_url,

            # 성능 메트릭
            "metrics": {
                "translation_latency_ms": translation_result["latency_ms"],
                "translation_tokens": translation_result["tokens_used"],
                "summary_latency_ms": summary_result["latency_ms"],
                "sentiment_confidence": sentiment_result["sentiment"]["confidence"],
                "total_latency_ms": (
                    translation_result["latency_ms"] + summary_result["latency_ms"]
                ),
            },
        }
```

---

### 5. 다음 단계

**완료된 문서**:
- ✅ 개발기획서_1_Frontend_Next.js_구조.md (PRD 요구사항 반영)
- ✅ 개발기획서_2_Backend_FastAPI_구조.md (PRD 요구사항 반영)
- ✅ 개발기획서_3_UIUX_TDS_Mobile_가이드.md (PRD 요구사항 반영)
- ✅ 개발기획서_4_AI_ML_파이프라인.md (PRD 요구사항 반영)

**남은 작업**:
- ⏳ 개발기획서_5_Infrastructure_배포.md (PRD 요구사항 반영 예정)
