# 프롬프트 템플릿 모음

단순 → 복잡 순서로 상황에 맞게 골라 사용.

---

## 빠른 선택 가이드

```
빠르게 쓰고 싶다           → 01-mini-template.md
코드 / 기술 작업이다        → 02-ropic-template.md
글쓰기 / 마케팅 작업이다    → 03-costar-template.md
팀 공유 / 반복 사용한다     → 03-costar-template.md
```

---

## 파일 목록

| 파일 | 단계 | 복잡도 | 적합한 상황 |
|------|------|--------|------------|
| [01-mini-template.md](01-mini-template.md) | 1단계 | 낮음 | 빠른 질문, 코드 작업, 1회성 |
| [02-ropic-template.md](02-ropic-template.md) | 2단계 | 중간 | 기술 작업, 분석, 보고서 |
| [03-costar-template.md](03-costar-template.md) | 3단계 | 높음 | 콘텐츠, 팀 공유, 자동화 |

---

## 진화 흐름

```
1단계 미니          2단계 ROPIC         3단계 CO-STAR
────────────        ────────────        ────────────
빠르게 시도  →  결과 다듬기  →  반복·공유·자동화
```

---

## 사용법

**Claude Code에서 참조**
```
@~/.claude/prompts/02-ropic-template.md
```

**새 기기 셋업 (한 번만)**
```bash
git clone https://github.com/ACACIANh/prompts ~/prompts
ln -s ~/prompts ~/.claude/prompts
```

**템플릿 수정 후 동기화**
```bash
cd ~/prompts && git add . && git commit -m "update" && git push
# 다른 기기에서
git pull
```
