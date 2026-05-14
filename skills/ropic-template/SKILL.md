---
name: ropic-template
description: Use when you need a structured prompt template for technical work, data analysis, reports, or reusable prompts. Outputs the ROPIC Template structure ready to fill in.
---

# ROPIC Template (2단계 — 중간)

일반 업무·기술 작업, 반복 사용, 데이터 분석, 보고서, 코드 리뷰에 사용.

## 템플릿

```
[Role]         당신은 {역할}입니다.
[Context]      상황: {배경 정보}
[Purpose]      목적: {달성 목표}
[Instructions] 조건:
                 - {조건 1}
                 - {조건 2}
[Output]       출력 형식: {형식 · 길이 · 언어}
```

## 작성 예시

```
[Role]         당신은 10년 경력의 시니어 백엔드 개발자입니다.
[Context]      상황: Python FastAPI 프로젝트에서 응답 속도 저하 발생
[Purpose]      목적: 병목 지점을 찾아 성능 개선안 제시
[Instructions] 조건:
                 - 주니어 개발자가 이해할 수 있는 수준으로 설명
                 - 보안 취약점도 함께 검토
[Output]       출력 형식: 문제점(심각도 상/중/하) → 개선 코드 → 한 줄 요약
```

## 적합한 상황
- 반복 사용 프롬프트
- 데이터 분석 / 보고서
- 코드 리뷰
- 팀 공유용 초안

## 다음 단계
콘텐츠·마케팅·팀 공유 자동화라면 `/costar-template` 사용.
