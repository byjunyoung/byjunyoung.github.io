---
title: "STORAGY"
subtitle: "실내 배송 로봇의 비언어적 HRI"
result: "성수 XYZ 사옥에서 BarisBrew와 연동해 층간 배송 운영 중"
org: "XYZ Inc."
year: "2025 – 현재"
role: "UX 디자이너"
responsibilities: ["HRI Design", "LED & Sound Feedback", "Expressive Display", "Front-end"]
keywords: ["hri", "delivery robot", "nonverbal interaction"]
link: { label: "스토리지 홈페이지", url: "https://xyzcorp.ai/STORAGY" }
tags: ["HRI Design", "LED & Sound Feedback", "Expressive Display", "Front-end"]
kind: case-study
cover: ./cover.png
loop: "/media/works/storagy/loop.mp4"
order: 3
draft: false
---

<div class="embed"><iframe src="https://www.youtube-nocookie.com/embed/TPq3F_mAeP8?start=28&rel=0&modestbranding=1" title="로봇 빌딩 솔루션 소개 영상. 28초부터 STORAGY 구간" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

## PROBLEM

실내 배송 로봇 STORAGY는 복도와 엘리베이터, 사무실에서 사람들과 함께 움직입니다. 지금 대기 중인지, 이동 중인지, 앞에 장애물이 있어 멈춘 건지, 배송이 끝났는지를 말없이 알려야 사람이 길을 내주고 물건을 찾아갑니다. 처음에는 로봇에 어떤 상태가 있는지 정리한 목록도, 상태를 표정과 빛으로 보여 줄 규칙도 없었습니다.

## APPROACH

로봇 상태를 먼저 정의하고 채널을 나눴습니다. 로봇이 보고하는 상태는 2갈래입니다. 부팅, 정상, 경고, 오류와 배터리 같은 시스템 상태, 그리고 대기, 주행, 도킹과 지금 하는 일 같은 운영 상태입니다. 시스템 상태는 운영자가 어디서든 한눈에 확인해야 하니 몸체 아래 LED와 사운드로, 주행 상태는 로봇 앞에 선 사람이 읽어야 하니 전면 디스플레이의 표정과 사운드로 알리기로 했습니다. 상태마다 디스플레이와 LED 피드백을 짝지은 표를 먼저 만들고 사운드는 나중에 추가했습니다. 정의한 상태대로 개발팀이 구현했고 실제 로봇에서 확인하며 고쳤습니다.

## SOLUTION

### 표정

<video src="/media/works/storagy/faces.mp4" aria-label="장애물·부팅·대기·충전·이동·배송 완료 여섯 상태의 표정을 라벨과 함께 보여 주는 영상" autoplay muted loop playsinline></video>

부팅, 대기, 이동, 장애물, 충전, 배송 완료 여섯 상태의 대표 표정과 애니메이션을 만들었습니다. 눈 2개의 위치와 크기, 움직임만으로 상태를 구분합니다.

### LED와 디스플레이

![사무실 복도에서 짐을 싣고 대기 중인 STORAGY](./01.jpg) ![로봇 전면 디스플레이의 두 눈 표정과 몸체 아래 LED](./02.jpg)

<video src="/media/works/storagy/led.mp4" aria-label="로봇 전면의 눈 표정과 몸체 아래 LED가 함께 켜지는 클로즈업 영상" autoplay muted loop playsinline></video>

![대표 상태 6가지에서 화면과 음성, LED가 각각 무엇을 알리는지 정리한 표](./03.jpg)

2026년 10월에 상태를 29개로 넓히면서 채널의 역할을 다시 나눴습니다. 화면은 지금 무슨 일인지, 음성은 사람이 알아야 할 일을 알립니다. LED는 다가가도 되는지, 사람이 필요한지를 멀리서도 알 수 있게 흰색, 초록, 주황, 빨강 4가지 색과 움직임으로 기준을 세웠습니다. 세 채널이 서로 다른 상태를 알리지 않도록 매핑 표 하나로 관리합니다.

화면과 음성은 로봇에 적용했고 LED는 기준까지만 정했습니다. 위 사진과 영상의 빛은 이 기준을 적용하기 전 모습입니다.

### 다층 배송

<video src="/media/works/storagy/delivery.mp4" aria-label="STORAGY가 복도를 지나 엘리베이터를 타고 사무실까지 배송하는 영상" autoplay muted loop playsinline></video>

BarisBrew가 만든 음료를 STORAGY가 받아 엘리베이터로 층을 옮겨 자리까지 배송합니다. 이 다층 배송의 시나리오와 상태를 정의하고 로봇을 원격으로 제어하는 운영 콘솔 MobileON의 기능과 화면을 기획했습니다. 엘리베이터를 호출하고 타고 목적층을 고르고 내리는 단계마다 표정을 더했고 경로가 막혔을 때, 오류와 비상정지 표정도 추가했습니다.

2026년 11월부터는 운영 콘솔 STORAGY ON을 개발팀과 함께 만들고 있습니다. 로봇 상태와 자가진단, 운행, 지도, 목적지, 충전대, 운영 설정 화면을 기획하고 디자인했으며 프런트엔드도 직접 개발하고 있습니다. 개발에는 AI 코딩 도구를 씁니다.

## IMPACT

서울 성수 XYZ 사옥의 로봇 빌딩 솔루션에서 BarisBrew와 연동해 층간 배송을 운영 중입니다.

다층 배송을 추가할 때도 처음에 정한 상태와 표정 규칙을 그대로 썼습니다. 이 규칙으로 엘리베이터 호출, 승차, 목적층 선택, 하차 4단계와 경로 막힘, 오류, 비상정지 표정을 추가했습니다.

## REFLECTION

**정상 흐름보다 예외가 어려웠다.**

STORAGY는 복도를 달리는 로봇입니다. 상태별 피드백을 정하려면 로봇이 어떤 순서로 움직이고 어디서 멈추는지, 무엇을 감지하고 무엇은 모르는지부터 알아야 했습니다. 일의 절반은 로봇이 어떻게 움직이는지 배우는 일이었습니다. 나머지는 그렇게 정한 상태와 피드백을 개발팀이 그대로 구현할 수 있는 단위와 형식으로 옮기는 일이었습니다. 표정, LED, 사운드로 채널을 나눈 것도, 상태별 매핑 표를 정본으로 삼은 것도 그 과정에서 나왔습니다.

이상적인 시나리오는 오히려 어렵지 않았습니다. 대기하고 이동하고 도착하는 흐름은 표정 6개로 설명됩니다. 어려운 건 그 밖의 상황입니다. 장애물을 만났을 때, 배송한 물건을 아무도 찾아가지 않을 때, 그래서 되돌아와야 할 때 로봇이 무엇을 보여 줘야 하는지는 한 번에 정의되지 않았고 지금도 현장에서 하나씩 채우고 있습니다. 로봇의 HRI는 출시하고 나서도 운영하면서 계속 고쳐야 한다는 걸 이 프로젝트에서 배웠습니다. 그래서 다시 한다면 무엇을 바꿀지는 아직 답하기 이릅니다.

저에게는 고정된 기기가 아닌 움직이는 로봇을 다루면서 실내 배송이라는 서비스 시나리오 전체를 다뤄 본 프로젝트입니다.
