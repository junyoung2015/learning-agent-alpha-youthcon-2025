# Create Learning PRD (MVP)

## Purpose
주제를 “공부 계획”이 아니라 **출력 스펙(PRD)** 으로 만든다.

## Inputs
- 학습 주제(예: Next.js 렌더링, SQL 인덱스, React hydration 등)
- 제약(시간/기간/목표)

## Steps (Interactive)
1) 사용자에게 주제와 기간(기본 1주), 하루 시간(기본 30~60m)을 묻는다.
2) “왜 지금/어디에 쓰나”를 한 문장으로 적게 한다.
3) 성공기준 4축(설명/구현/진단/비교)을 사용자 표현으로 채운다.
4) 1주 스프린트 Story 5개(설명/질문/실험/면접/전이)를 생성하되,
   사용자가 현실적으로 수행 가능한 수준으로 줄인다.
5) Verification Gate 규칙을 함께 적는다.
6) 아래 템플릿으로 결과물을 저장한다:
   - templates/learning-prd-tmpl.yaml → docs/learning/learning-prd.md
