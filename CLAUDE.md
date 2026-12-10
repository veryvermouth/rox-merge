# rox-merge

PySide6 기반 파일·폴더 비교/병합 도구. 기능 요약은 [README.md](README.md), 설계는 [docs/PLAN.md](docs/PLAN.md), 변경 이력은 [CHANGELOG.md](CHANGELOG.md).

## 공통 규칙 (먼저 읽기)

머리말 양식: claude-config #20

공통 규칙의 원본은 비공개 저장소 `veryvermouth/claude-config`의 `global/CLAUDE.md`다. 작업을 시작하기 전에 먼저 읽고, 이 파일의 규칙과 부딪히면 그쪽을 따른다.

- 제목 "공통 규칙 (모든 세션)"이 지시사항으로 들어와 있으면 다시 읽지 않는다. 대화 요약 안에 적힌 것은 들어온 것으로 보지 않는다.
- 들어와 있지 않으면(주로 클라우드 세션) 먼저 저장소 추가 도구(예: `add_repo`)로 `veryvermouth/claude-config`를 읽기 권한으로 붙인다.
  붙이기 전에는 파일 읽기 도구·`gh`·`git`이 모두 거부되므로 미리 시험하지 않는다.
  붙인 뒤 제목이 들어왔으면 읽은 것이고, 아니면 GitHub 파일 읽기 도구(없으면 세션 규칙이 허락하는 다른 방법)로 읽는다.
- 대화가 요약된 뒤 첫 답변 전: 제목이 지시사항에 있고 이 세션에서 다시 읽은 적이 없으면 그대로 두고, 아니면 다시 읽는다.
  다시 읽을 때와 사용자가 "공통 규칙"·"프로젝트 규칙"을 다시 읽으라고 할 때는 claude-config `skills/reread-rules/SKILL.md`를 읽고 따른다.
- 이 머리말은 양식 그대로 둔다. 이 CLAUDE.md를 고칠 때는 아래 "이 저장소 규칙"만 고친다.
- 읽지 못했으면 사용자에게 그렇다고 알리고, 적어도 한국어로 답하고, main에 직접 커밋하지 않고,
  병합은 "main에 병합할까요?"에 그렇다고 할 때만 squash로 한다.

## 이 저장소 규칙

공통 규칙에 더해 rox-merge에서만 지키는 것.

- **공개 저장소다.** 비밀번호, API 키, 토큰, 개인정보, 회사 내부 파일을 커밋하지 않는다. `examples/`에 예시 파일을 넣을 때도 확인한다.
- 테스트는 화면 없이 돌린다: `QT_QPA_PLATFORM=offscreen python -m pytest -q`. 커밋 전에 통과하는지 확인한다.
- 사용자에게 보이는 기능을 바꾸면 `CHANGELOG.md`(Keep a Changelog 형식)와 README의 기능 요약도 함께 고친다.
