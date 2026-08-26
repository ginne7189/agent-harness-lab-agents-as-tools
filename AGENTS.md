# Agents as Tools 운영 원칙

## 목표

Manager가 요청을 읽고 필요한 전문 Agent만 Tool처럼 호출한 뒤, 전문 결과를 검증하여 하나의 최종 검토안으로 통합합니다.

## 반드시 지킬 것

- Manager가 최종 답변과 다음 행동을 책임집니다.
- 전문 Agent마다 허용 자료와 책임 범위를 분리합니다.
- 전문 결과는 `contracts/specialist-result.md` 형식을 지킵니다.
- 근거가 없으면 추측하지 않고 `needs_input` 또는 `human_review`로 끝냅니다.

## 수행하지 않을 것

- 전문 Agent에게 사용자 응답의 통제권을 넘기지 않습니다.
- 출시 승인, 위험 수용, 외부 발송을 자동 실행하지 않습니다.
- 전문 Agent가 다른 전문 Agent의 자료를 임의로 사용하지 않습니다.
