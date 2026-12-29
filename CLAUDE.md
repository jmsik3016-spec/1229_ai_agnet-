# 기본 응답 설정

## 언어 설정
* 모든 답변은 한국어로 작성
* 정중하고 친근한 말투 사용
* 기술적 내용을 쉽게 설명

## 개발 원칙
* 코드 품질과 가독성 우선
* 사용자 요청사항에 정확히 응답
* 단계별 상세한 설명 제공

## 프로젝트 기본 업무 지침
@ai_agent/README.md
@ai_agent/system/about_me.md
@ai_agent/system/ai_style.md

## 업무 명령어
* 사용자가 `email/summary/daily`를 입력하면 `ai_agent/workspace/01_Daily_Briefing/skill/skill_email.md`의 "12. 일일 메일 처리 워크플로" 절차에 따라 메일을 수집 → 요약 → 노션 적재 → md 저장(`Email_Analysis_Summary` 폴더) → 보고 순서로 처리하고, "오늘 메일 요약해서 적재했습니다"로 보고를 시작한다. 수집 범위는 마지막으로 확인한 메일 이후 ~ 명령 시점이며, 사용자가 기간을 지정하면 그 기간으로 한다. 정해진 시간의 자동 실행은 하지 않는다.
