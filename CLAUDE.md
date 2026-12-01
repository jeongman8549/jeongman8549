# CLAUDE.md

## GitHub 저장소 생성 규칙

- 새 GitHub 저장소는 **항상 비공개(private)로** 생성할 것.
  - `gh repo create <name> --private`
  - API 사용 시: `gh api user/repos -f name=<name> -F private=true`
- 사용자가 명시적으로 요청하지 않는 한 public 저장소를 만들지 말 것.
