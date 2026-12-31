---
title: "RBMS"
subtitle: "One screen for a building's robots and equipment"
result: "Robots and equipment of the Seongsu headquarters shown on one screen"
org: "XYZ Inc."
year: "2026 – Present"
role: "UX Designer"
responsibilities: ["System UX", "Information Architecture", "Dashboard Design", "Front-end"]
keywords: ["robot fleet", "building management", "dashboard", "signage", "ai agent"]
tags: ["System UX", "Information Architecture", "Dashboard Design", "Front-end"]
kind: case-study
cover: ./cover.jpg
loop: "/media/works/rbms/loop.mp4"
order: 4
draft: false
---

<div class="embed"><iframe src="https://www.youtube-nocookie.com/embed/TPq3F_mAeP8?rel=0&modestbranding=1" title="The Robot Building Solution film" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

## PROBLEM

Inside one building a guide robot, a delivery robot, a patrol robot, a cleaning robot, and a barista robot all work at once. Alongside them run the CCTV cameras, the climate sensors, and the elevators. But each robot had its own monitoring screen, and the equipment had to be checked on yet another one. The building manager had no screen that showed at a glance what state the building was in. RBMS is the console that shows these robots and this equipment on one screen.

Visitors passing through the lobby also had little way of knowing that robots were at work in the building.

## APPROACH

![Diagram of what is managed, the shared state fields, and the two surfaces they go out to](./01.jpg)

My part began with defining what would be managed, what state each thing reports, and what screens were needed. For five types of robots and three types of equipment, I documented what to call each one and on which screen and how to show it.

I unified the status fields into four: battery, location, operating status, and current task. To compare eight types that differ in form and role on one screen, the fields had to be the same. Equipment has no battery and never moves, but I left those fields blank instead of removing them. When fields sit in a different place on each row, the list is harder to read.

A robot that is switched off and a robot that has lost its connection are shown as different states, because the manager has to do different things for each. If a robot does not update its status for more than 30 seconds, the server marks it as Disconnected.

I split the screens into two kinds. Both use the same status data, but the web console is a screen the building manager operates, and the lobby signage is a screen visitors only look at.

## SOLUTION

### Web console

![The web console dashboard and the robot dispatch view. Left, the cross-section of the building and the alert feed; right, a dispatched cleaning robot's progress and the task queue](./03.jpg)

Robot positions sit on a cross-section of the building, and the status of robots and equipment collects in one panel. Selecting an item opens its battery, location, and current task. Anything abnormal is announced at one of three levels: information, warning, urgent. From an alert you can open the CCTV at that spot or dispatch a robot. A dispatched robot shows its progress as moving, working, and done, and anything waiting stacks up in a task queue. Switching the first-floor lights and air conditioners, connecting robots and IoT devices, renaming them, managing floor information and notices, and issuing accounts all happen in the web console.

### Lobby signage

The same data, rearranged for visitors. Robots are shown floor by floor on a cross-section of the building, so you can see from a distance what is moving on which floor. Beside it sit the equipment status, the robot roster, and the building's notices. Notices and the floor-by-floor tenant directory used to be uploaded as images and are now typed text. I set the direction; the engineering team built the server side. The building manager can now edit them straight from the web console, and the lettering is sharp now. The freestanding display in the lobby also cycles through images uploaded from the web console.

### AI agent

<video src="/media/works/rbms/console.mp4" aria-label="The lobby conversation view and the building-section dashboard side by side" autoplay muted loop playsinline></video>

A button at the top of every web console screen opens ROBI, the chat panel. You ask in plain language, for example "Summarize the status of the robots in the building," and the answers and robot event alerts stack up in the same timeline.

## IMPLEMENTATION

I wrote the requirements, the information architecture, and the screen specs, and designed the dashboard and the signage. For the September 2026 redesign I handled planning and design, built the front end myself, and applied the company design system to every screen. I used AI coding tools for the implementation. The engineering team built the server, and we checked the screens against the real robots and equipment.

A simulation mode and a live-data mode share one interface, so the whole flow can be shown where there is no robot and no server to connect to.

## IMPACT

Control that had been scattered across individual robots is now held at the level of the building. The web console shows the robots and equipment at the Seongsu headquarters on one screen and switches the first-floor lights and air conditioning on and off. The content on the lobby signage and the freestanding display is also managed from the web console.
