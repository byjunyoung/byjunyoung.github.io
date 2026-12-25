---
title: "product"
subtitle: "기획서 작성부터 화면 검수까지, 디자이너와 PM을 위한 AI 스킬"
year: "2026"
stack: "Agent Skills, Figma Plugin API, Python"
status: "공개"
links: [{ label: "GitHub", url: "https://github.com/byjunyoung/product-skills" }]
cover: ./cover.png
order: 4
draft: false
---

기획서를 쓰고, 화면을 그리고, 검수하는 일을 돕는 AI 스킬 모음입니다. 실무에서 필요할 때마다 하나씩 만들었습니다.

처음에는 피그마용 fig와 기획서용 pm으로 나뉘어 있었고 UX 파트에서 함께 썼습니다. 둘을 합치면서 스킬 이름을 prd, design, review처럼 실무에서 쓰는 말로 바꿨습니다.

`/product:review`는 기획서와 시안을 함께 검수합니다. 간격과 화살표는 스크립트로 재고 사용성은 정해 둔 기준으로 봅니다. 기획서에는 있는데 시안에 없는 화면도 찾습니다.

`/product:whats-new`는 배포로 바뀐 점을 화면 GIF와 함께 정리합니다. 피그마가 없으면 화면은 HTML로 그립니다. 피그마나 티켓에 쓰기 전에는 미리보기를 보여 주고 승인을 받습니다.

![review가 한 섹션에서 잡아낸 3가지 문제](./01.png)

![아무도 안 그린 화면을 자리표시 프레임으로 먼저 채워 둔 모습](./02.png)

![prd, wireframe, design, review, prototype과 code, qa로 이어지는 흐름과 그 아래를 받치는 task, 따로 쓰는 whats-new와 slides, worklog](./03.png)

![기준이 있는 결함과 기준이 없는 관찰을 나눠 적은 QA 보고서](./04.png)
