---
name: agents-as-tools
description: 한 Manager가 필요한 전문 Agent를 Tool처럼 호출하고 전문 결과를 모아 최종 답변을 책임질 때 사용합니다.
---

# Agents as Tools Skill

1. 요청의 범위와 필수 입력을 확인합니다.
2. 필요한 전문 역할만 선택하고 선택 이유를 기록합니다.
3. 역할별 허용 자료와 과업을 분리합니다.
4. 전문 결과를 Result Contract로 받습니다.
5. 누락과 충돌을 표시하고 Manager가 결과를 통합합니다.
6. 자동 승인하지 않고 완료, 추가 입력, 사람 확인 중 하나로 끝냅니다.
