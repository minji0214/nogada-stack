# nogada-stack
현실 노가다 개발자의 생존 스택

매주 반복해서 겪는 문제 하나를 골라, 다음부터 다시 쓸 수 있는 도구로 만듭니다.

| 도구 | 이렇게 요청해 보세요 | 진행 상황 |
| --- | --- | --- |
| [ux-writer](skills/ux-writer/SKILL.md) | 이 결제 버튼 문구가 어색해. 다듬어 줘. | 지침 초안과 규칙 7개 |
| [slack-share](skills/slack-share/SKILL.md) | 방금 해결한 거 핵심만 슬랙용으로 써 줘. | 첫 줄에 결론·요청, 붙여넣기용 본문 |
| [resource-guard](skills/resource-guard/PLAN.md) | 컴퓨터가 멈추기 전에 원인을 알려 줘. | 설계 단계 |

## 초안 사용법
AI에 해당 SKILL.md와 작업 내용을 함께 전달하세요. UX 검토 시 references/rules.json도 함께 첨부하세요. 자동 설치나 실행 환경별 테스트는 아직 진행하지 않았습니다.

## 개인 연구 자료
research/에는 8개 서비스의 9개 출처에서 수기로 정리한 문구 57건과 생성 스크립트가 있습니다. 과거 배민 앱 화면과 공개 웹을 구분했고, 국내 앱 전체를 대표하는 표본은 아닙니다.

python3 research/build_seed.py 로 스크립트에 기록된 표본을 같은 폴더의 JSON으로 다시 만듭니다. 기존 JSON을 덮어쓰므로 수동 추가는 스크립트에서 하세요. 웹 수집은 실행하지 않습니다. 공개용 규칙은 별도 파일이며 자동 갱신되지 않습니다.

공개 저장소에 올릴 때 연구 자료가 포함되지 않도록 .gitignore에 등록했습니다. ZIP 자체에는 연구 자료가 들어 있으므로 공개할 때는 압축을 풀고 git status로 파일을 확인하세요.

## Codex에서 사용하기
저장소 루트에서 아래 명령을 실행하면 두 스킬이 개인 스킬 폴더에 연결됩니다. 같은 이름이 이미 있으면 기존 경로를 먼저 확인하세요.

```sh
mkdir -p "$HOME/.agents/skills"
for skill in ux-writer slack-share; do
  dest="$HOME/.agents/skills/$skill"
  if [ ! -e "$dest" ] && [ ! -L "$dest" ]; then
    ln -s "$PWD/skills/$skill" "$dest"
  fi
done
```

새 대화에서 `$ux-writer` 또는 `$slack-share` 뒤에 요청을 적으세요. [점검 사례 5건](tests/scenarios.md)은 스킬 파일을 직접 읽는 방식으로 확인했습니다. 자동 호출은 별도로 확인해야 합니다.
