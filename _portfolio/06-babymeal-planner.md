---
title: "BabyMeal Planner (유아 식단 AI 챗봇)"
excerpt: "AI 기반 영유아 맞춤 식단 생성 웹앱. Next.js + Supabase + Gemini API. 개인 프로젝트."
header:
  teaser: /assets/images/project-babymeal.png
sidebar:
  - title: "유형"
    text: "개인 프로젝트"
  - title: "기간"
    text: "2026.01 ~ 진행 중"
  - title: "역할"
    text: "기획, 설계, 풀스택 개발 (1인)"
  - title: "기술 스택"
    text: "Next.js 16, React 19, TypeScript, Tailwind CSS, Supabase (PostgreSQL), Google Gemini API"
  - title: "링크"
    text: "[GitHub](https://github.com/jckim0721)"
---

## 프로젝트 개요

아이의 성장 단계, 알레르기, 식이 제한에 맞춰 **AI가 맞춤 식단을 자동 생성**하는 웹 애플리케이션입니다. 실제 육아 경험에서 출발한 프로젝트로, 직접 기획부터 풀스택 개발까지 수행하고 있습니다.

---

## 주요 기능

### 1. 3단계 식단 생성 워크플로우
- **Step 1**: 35가지 식재료 DB에서 카테고리별 필터링, 실시간 검색, 월령별 제한 적용
- **Step 2**: 날짜·끼니별 스케줄 설정 (아침/간식/점심/저녁)
- **Step 3**: AI 생성 식단 주간 캘린더 뷰 + 레시피 상세 모달

### 2. 홈 대시보드
- 오늘의 식단, 주간 통계, 인기 식단 랭킹
- 아이 프로필 요약 및 빠른 식단 생성

### 3. 인증 & 데이터 관리
- Supabase Auth (Google OAuth) 기반 인증
- Row Level Security (RLS) 적용된 8개 테이블 설계
- 아이 프로필, 알레르기, 식단 계획 CRUD API

---

## 기술적 특징

- **모바일 퍼스트** 반응형 디자인 (하단 네비게이션)
- **TypeScript** 전체 적용으로 타입 안전성 확보
- **Supabase RLS** 정책으로 사용자 데이터 격리
- **Next.js App Router** + API Routes로 서버리스 아키텍처 구현

---

## 현재 상태

| 단계 | 내용 | 상태 |
|------|------|------|
| Phase 1 | Core UI/UX | **완료** |
| Phase 2 | Backend & Supabase 연동 | **완료** |
| Phase 3 | Gemini API 식단 생성 엔진 | 진행 예정 |
| Phase 4 | Google Calendar 연동 | 계획 |
| Phase 5 | 커뮤니티 기능 | 계획 |

---

## 이 프로젝트의 의미

C# WPF 7년 경력의 데스크톱 개발자가 **모던 웹 풀스택 개발**로 영역을 확장한 프로젝트입니다. React, TypeScript, 서버리스 아키텍처 등 최신 웹 기술을 실전에 적용하며 빠르게 학습·구현했습니다.
