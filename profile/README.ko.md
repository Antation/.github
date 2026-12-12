<p align="center"><img src="https://raw.githubusercontent.com/Antation/.github/main/profile/banner.png" alt="Antation · Plugin Open Source" width="100%"></p>

<p align="center"><a href="https://github.com/Antation">English</a> · <b>한국어</b></p>

## 누구나 만들어 올리는 Antation 오픈소스 플러그인

**Antation Plugin OSS** 는 [Antation](https://antation.com)에 들어갈 플러그인을 누구나 자유롭게 만들고 올릴 수 있는 오픈소스 프로젝트예요. 정리본, 문제 만들기, 암기 카드처럼 공부에 쓰는 자기만의 방식을 플러그인(Claude 스킬)으로 만들어 올려 주세요. Antation 팀이 심사해 합친 플러그인은 누구나 설치해 쓸 수 있어요.

## 저장소

| 저장소 | 내용 |
|---|---|
| [med-notes](https://github.com/Antation/med-notes) | 의대생을 위한 정리 노트 스킬 모음. 첫 스킬은 족보·교수님 강조를 색으로 가른 표 정리본 |

## 플러그인 만드는 법

1. 올릴 저장소(예: [med-notes](https://github.com/Antation/med-notes))를 포크해요.
2. `templates/plugin` 폴더를 `plugins/<플러그인 이름>/` 으로 복사해요.
3. 채워요.
   - `.claude-plugin/plugin.json`: 이름과 한 줄 소개
   - `skills/<이름>/SKILL.md`: Claude 에게 무엇을 어떤 순서로 만들지 알려 주는 본문
   - `README.md`: 쓰는 법과 지어낸 예시
4. 직접 써 봐요: `claude --plugin-dir plugins/<플러그인 이름>`
5. PR 을 열어요. 이미 쓰던 스킬이 있다면 그 폴더를 그대로 넣어도 돼요.

## 심사와 머지

- 모든 PR 은 **Antation 팀의 심사를 거친 뒤 머지돼요.**
- 머지된 플러그인만 설치 목록에 올라가요.
- 실제로 공부에 쓰이는지, Claude 에게 분명하게 말하는지 봐요. 스크립트·훅·MCP 가 들어 있으면 더 꼼꼼히 봐요.
- 족보·강의록·전사본 원문, 학교·교수님 실명, 남의 프롬프트를 허락 없이 옮긴 것은 머지하지 않아요.

자세한 기준은 각 저장소의 `CONTRIBUTING.ko.md` 에 있어요. 문서는 영어가 기본이고 한국어판이 함께 있어요. 스킬은 사용자가 쓰는 언어로 대답해요.

## 설치

```
/plugin marketplace add Antation/med-notes
/plugin install table-notes@med-notes
```

