---
title: "product"
subtitle: "AI skills for designers and PMs, from writing the spec to reviewing the screens"
year: "2026"
stack: "Agent Skills, Figma Plugin API, Python"
status: "Public"
links: [{ label: "GitHub", url: "https://github.com/byjunyoung/product-skills" }]
cover: ./cover.png
order: 4
draft: false
---

A set of AI skills for writing specs, drawing screens, and reviewing them. I built them one at a time as I needed them at work.

They started as two plugins, fig for Figma and pm for specs, and my UX team used them too. When I merged the two, I renamed the skills with the words we use at work, like prd, design, and review.

`/product:review` checks the spec and the design together. Scripts measure spacing and arrows, and usability is judged against set criteria. It also finds screens that are in the spec but missing from the design.

`/product:whats-new` writes up what a release changed, with a GIF of each change. Without Figma, screens are drawn in HTML. Before writing to Figma or a ticket, it shows a preview and asks for approval.

![Three problems review caught in one section](./01.png)

![Screens nobody drew yet, stubbed as placeholder frames](./02.png)

![The flow from prd through wireframe, design, review, and prototype and code to qa, with task underneath, and whats-new, slides, and worklog on their own](./03.png)

![A QA report that lists defects that have a criterion separately from observations that have none](./04.png)
