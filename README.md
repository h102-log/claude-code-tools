# claude-code-tools

Claude Code에서 쓰는 도구 네 개를 모은 저장소입니다. 원래 따로 있던 저장소를 커밋 이력째 합쳤습니다.

| 폴더 | 무엇인가 | 설치 |
|---|---|---|
| [`ctx_index`](ctx_index/) | 대화를 압축한 뒤에도 앞선 요청·답변 원문을 찾게 해 주는 턴 색인 훅 | [설치 도우미](ctx_index/README.md#설치) |
| [`handoff`](handoff/) | 세션을 멈추고 인수인계 작업지시서를 쓰거나, 새 세션에서 이어받는 스킬 | 플러그인 `handoff` |
| [`spec`](spec/speclite/) | 결정·완료 조건·남은 것을 적는 얇은 스펙(speclite) | 플러그인 `speclite` |
| [`brief`](brief/) | 거친 작업 지시를 에이전트용 위임 프롬프트로 바꾸는 스킬 | [`SKILL.md` 복사](brief/README.md#쓰는-법) |

플러그인은 Claude Code 안에서 설치합니다.

```text
/plugin marketplace add h102-log/claude-code-tools
/plugin install handoff@claude-code-tools
/plugin install speclite@claude-code-tools
```

각 폴더의 문서에 나오는 "저장소 루트"는 그 폴더를 가리킵니다. 명령은 해당 폴더로 이동해서 실행합니다. `ctx_index`와 `handoff`는 MIT 라이선스이고, 전문은 각 폴더의 `LICENSE`에 있습니다.
