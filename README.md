# DOJANG

외국인 유학생이 비자, 보험, 학교 공지, 알바를 채팅 하나로 확인하는 AI 행정비서입니다. 저는 **AI 채팅과 규정 검색**을 맡았습니다.

<p>
  <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude API">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Express-404040?style=flat-square&logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
</p>

국민대 AI 빌더 챌린지 2026 **대상** · 5인 팀 · 2026.10.3 하루

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/heezzing/dojang/main/assets/chat-m.png">
    <img src="assets/chat.png" alt="알바 시간을 묻자 규정 검색 도구로 관련 조항을 찾아 출처와 함께 답한 채팅 화면">
  </picture>
</p>

대회 날의 코드를 다시 켜서 찍은 화면입니다. AI를 연결하지 않고 규정 검색만으로 답한 모습입니다.

## 누가 무엇을 만들었나

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/heezzing/dojang/main/assets/parts-m-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/heezzing/dojang/main/assets/parts-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/heezzing/dojang/main/assets/parts-m.svg">
    <img src="assets/parts.svg" alt="파란 칸이 제가 만든 것: 첫 화면, 메인, 채팅, 설정 화면과 AI 오케스트레이터, 규정 검색, 캘린더 등록, 공지 수집">
  </picture>
</p>

## 제가 한 일

팀 커밋 36개 중 [16개](https://github.com/nam5588/galaba/commits/main/?author=heezzing)가 제 커밋입니다.

- **AI 오케스트레이터** ([코드](backend/src/chat/orchestrator.ts))<br>질문을 보고 도구 7개 중 필요한 것을 골라 부르고, 결과를 답 하나로 합칩니다. 여러 도구를 동시에 부르고, 질문마다 다섯 번까지만 부릅니다. AI가 응답하지 않으면 도구가 찾은 것만으로 답합니다.
- **규정 검색** ([코드](backend/src/rag/regulations.ts))<br>학칙, 학교 규정, 출입국관리법 등 문서 14개를 조항 단위로 나눠 찾습니다. 답에는 근거가 된 조항을 붙입니다. 근거를 못 찾으면 확인하지 못했다고 말하고, 물어볼 곳을 알려 줍니다.
- **도구 규격** ([코드](backend/src/tools/types.ts))<br>채팅에 기능을 붙이는 방법을 먼저 정하고, 팀원 기능 자리에는 예시 자료를 넣어 돌려 봤습니다. 그 뒤 팀원들이 같은 방법으로 비자, 시간표, 학업 기능을 연결했고, 알바 기능은 제가 연결했습니다.
- **화면**<br>v0로 만든 초안을 옮겨 와 채팅이 가운데 오는 메인 화면으로 바꾸고, 첫 화면과 설정 화면을 더했습니다. 모든 화면의 메뉴를 하나로 맞추고, 한국어, 영어, 우즈베크어, 러시아어로 볼 수 있게 했습니다.
- **공지 수집** ([코드](backend/src/notices/crawler.ts))<br>국민대 홈페이지의 공지를 모아 공지 화면과 채팅에 보여 줍니다. 홈페이지가 안 열리면 예시 공지를 대신 보여 줍니다.
- **팀 작업 규칙** ([코드](.claude/hooks/guard-git.mjs))<br>모두가 한곳에 바로 올리는 방식이라, 올리기 전에 자동으로 점검하고 남의 작업을 덮어쓰는 명령과 비밀 파일을 막는 장치를 만들었습니다.

## 찾아서 고친 것

| 찾은 문제 | 고친 방법 |
|---|---|
| "학기 중에 알바는 몇 시간까지 할 수 있어?"라고 물어도 허용 시간 조항이 안 나옴 | 규정에 쓰인 낱말(주당, 주중, 주말)을 질문에 더해 찾게 함 |
| 캘린더 버튼을 만들지 않고 "만들어 뒀어요"라고 답함 | 실제로 만든 것이 없으면 그 문장을 지움 |
| 데모용 알바 공고가 진짜처럼 보임 | 제목에 [예시]를 붙이고, AI도 예시라고 밝히게 함 |
| 배포본에 학칙 자료가 빠짐 | 배포할 때 자료가 꼭 들어가게 함 |
| 배포본에서 첫 화면 그림이 빈칸 | 그림을 변환하지 않고 그대로 보내게 함 |

첫 번째 문제는 고치기 전과 뒤의 코드에 알바 질문 5개를 똑같이 넣어 비교했습니다. 허용 시간 조항이 맨 위에 나온 질문이 0개에서 5개 모두로 늘었습니다. (2026-12-30)

## 팀원이 한 일

비자·보험 계산, 공지·시간표·학업 화면, 알바 공고와 매칭, 서버 초기 설정과 배포 설정, 유학생 설문과 발표는 팀원들이 했습니다. 대회가 끝난 뒤에는 팀원이 메인 화면을 새로 꾸며서, 지금 서비스의 첫 모습은 위 사진과 다릅니다.

## 지금 상태

[galaba.vercel.app](https://galaba.vercel.app)은 열려 있지만 AI 연결이 끊겨서, 질문하면 도구가 찾은 결과만 나옵니다. (2026-12-30 확인) 학생 정보와 알바 공고는 데모용입니다.

## 만든 방법

맡은 기능의 [기획서](docs/PRD-ai-chat-orchestration.md)를 쓰고 방향을 정하는 일은 제가 하고, 코드는 코딩 에이전트(Claude Code)에 맡겼습니다. 결과는 기획서에 적은 완료 기준 9개로 확인했습니다. 코드를 올리기 전에는 자동 점검(타입 검사와 테스트)을 거치게 했습니다.

[서비스](https://galaba.vercel.app) · [팀 저장소](https://github.com/nam5588/galaba) · [포트폴리오](https://heezzing.github.io)
