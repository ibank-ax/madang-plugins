---
name: works-knowledge
description: WORKS.MADANG에서 연결 문맥과 내 업무·프로젝트·운영·회의의 제목·상태·일정 메타데이터를 조직 권한으로 읽고, 업무 쓰기를 허용한 연결에서는 내 작업을 업무로 만들고 진행·외부 링크를 기록한다. 본문·거래·결재 목록·발송은 포함하지 않는다.
---

# WORKS.MADANG 읽기

연결된 `works` MCP 도구를 사용한다. 처음 조직 문맥이 필요하면 인자 없는 `get_connection_context`로 연결 계정·조직을 확인한다. 표시값이 없으면 확인 불가로 남기며 조직이나 계정을 추정하지 않는다.

사용자의 요청에 필요한 읽기 도구만 호출한다. 프로젝트 열람은 `list_projects`로 찾고 `get_project`로 읽는다. 서버가 제공하는 현재 도구 설명·페이지 크기를 따르며, 사용자가 보낸 tenant·조직 식별자로 권한 경계를 바꾸지 않는다. 권한 밖 객체를 찾지 못해도 그 존재를 추정하지 않는다.

일반 권한은 `works:read`이고, 이 패키지는 scope를 따로 지정하지 않는다(서버가 광고하는 scope도 `works:read` 하나다). 일반 권한의 도구는 `get_connection_context`, `list_projects`, `get_project`, `list_operations`, `get_operation_summary`, `list_my_tasks`, `get_my_task`, `list_my_meetings`, `get_meeting`의 9개다. 제목·상태·일정 메타데이터만 읽으며 회의 녹취·요약 본문·거래·결재 목록/본문·첨부·근태·경비·영수증·메일·파일 본문은 제외한다. `works:read`만 받은 연결에서는 쓰기·발송·승인·모델 호출을 시도하지 않는다.

업무 쓰기 권한 `works:write`는 동의 화면에서 사용자가 직접 고른 연결에만 있고, 그때만 `create_task`, `update_task`, `add_task_link` 3개가 `tools/list`에 보인다. 화면과 같은 권한 검사를 받으며 모든 쓰기가 감사 기록에 남는다. 사용자가 맡긴 작업을 기록할 때만 쓴다.
- 호출마다 새 `request_id`(UUID)를 만들고, 같은 요청을 다시 보낼 때(시간 초과 · 결과 불명)는 같은 값을 쓴다. 같은 값으로 다른 내용을 보내지 않는다.
- 기존 업무를 바꾸는 `update_task`·`add_task_link`는 마지막으로 읽은 `version`을 `expected_version`으로 보낸다. 409(방금 바뀜)이면 `get_my_task`로 다시 읽고 사용자 의도와 맞는지 확인한 뒤 다시 보낸다. 자동으로 덮어쓰지 않는다.
- 진행은 `update_task`의 `status`·`progress_note`로, PR·이슈는 `add_task_link`(`github_pr`·`dev_issue`·`url`, https 만)로 남긴다. 업무 삭제·결재·발송 도구는 없다.
- 거절(권한 없음·찾을 수 없음·형식 오류·읽기 전용)은 그대로 사용자에게 알리고 우회하지 않는다.

민감 권한 `works:expenses:read`는 광고하지 않는다. 연결할 때 이 scope를 명시적으로 요청해 회계 부서 그룹 구성원이 동의한 연결에만 지출 읽기 도구 5개(`list_card_expenses`, `get_card_expense`, `list_corporate_cards`, `list_members`, `list_groups`)가 보인다. 구성원이 아니면 동의해도 `works:read`만 발급된다. `tools/list`에 없는 도구를 호출하거나 민감 scope를 임의로 추가 요청하지 않는다.

연결 오류나 401이면 `works-setup`의 OAuth 연결 절차로 안내한다. 결과에 실제 연결 조직과 읽은 범위를 구별하고, 토큰·인가 code·이메일 원문을 로그·공유 산출물에 옮기지 않는다.
