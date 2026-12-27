---
title: "DEUX"
subtitle: "Face, sound, and voice for a semi-humanoid, and its operations console DEUX ON"
result: "Greeted people with these faces, sounds, and voice in the 2026 product film and Robot Building Solution demos"
org: "XYZ Inc."
year: "2026 – Present"
role: "UX Designer"
responsibilities: ["HRI Design", "Expression & Sound", "Product Design", "Front-end"]
keywords: ["humanoid", "hri", "expressive display", "teleoperation", "react"]
link: { label: "DEUX Website", url: "https://xyzcorp.ai/DEUX" }
press:
  - { label: "ETNews", url: "https://www.etnews.com/20260427000375" }
  - { label: "Money Today", url: "https://www.mt.co.kr/future/2026/04/27/2026042714215233568" }
  - { label: "Robot News", url: "https://www.irobotnews.com/news/articleView.html?idxno=46089" }
tags: ["HRI Design", "Expression & Sound", "Product Design", "Front-end"]
kind: case-study
cover: ./cover.jpg
loop: "/media/works/deux/loop.mp4"
order: 0
draft: false
---

<div class="embed"><iframe src="https://www.youtube-nocookie.com/embed/tqhQTiX0NPw?rel=0&modestbranding=1" title="The DEUX product film" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

## PROBLEM

DEUX is a semi-humanoid that works next to people in stores. It has no human face. The two cameras between its arms are its eyes and its expression display. With only those two eyes, sound, and a voice it has to convey what it is looking at and what it is about to do, so that people give it room and talk to it. At the start, nobody had decided which faces and sounds it needed, or in what units they would be defined and loaded onto the robot.

There was a problem on the operating side too. The screen that controls the 14 arm joints, the hands, the drive base, and the lift was a developer tool built by engineering, with no document defining it, so the code was the only reference. It had to become a product screen that on-site operators and remote pilots could use as well.

## APPROACH

I split the channels into face, sound, voice, and gesture, and defined each channel's vocabulary in one database. Each row holds the name engineering calls as a trigger, when it is used, and which file it is. Emotion and intent go through the eyes and the voice, and sound is kept for system and state signals that are awkward to put into words.

For DEUX ON, the operations console, I wrote the PRD that would serve as the screen's baseline, laid out the screen as an HTML prototype, then built the screens on the React app the Robot Automation team had ported. The Robot Automation team owns the backend; the UX part manages the front-end repository. I used AI coding tools for the implementation.

The Robot Design team shaped the robot, the Robot Intelligence team put the faces on the robot and prepared the demos, and the Robot Automation team owned control and the backend. My part, in between, was defining the interaction and the operations screen.

## SOLUTION

### Faces

<video src="/media/works/deux/faces.mp4" aria-label="DEUX's eight emotion faces and its blink, playing together in a 3x3 grid" autoplay muted loop playsinline></video>

I first set the authoring rule: every face is made from the position, size, motion, and color of two eyes alone. On that rule I defined emotions such as happiness, laughing, heart, sparkle, surprise, fear, sadness, and anger; four gaze directions for following a person; blinking and looking around; and state faces for booting, loading, sleep, charging, and error. Booting was designed as one sequence of eye motion, sound, and movement.

### Sound and voice

Sound is kept to short cues at moments when something changes, such as power on, power off, and alerts; the eyes carry the emotion. For demos I made a mapping table so that one button plays a face and then its sound. We also set a standard for six system earcons sharing one timbre, but dropped the actual production. The device has only the representative demo sounds today, and the standard is kept for when the work picks up again. The rule against turning emotion into sound has one exception: joy, sadness, and surprise sounds are in use for filming and demos, to be looked at again once the conversational voice is properly in service.

The voice was chosen by having candidates read the same lines. I wrote the persona brief for a bright, curious tone so it would not overlap with BarisBrew's calm voice, and gave each demo line a matching face.

### DEUX ON

![The DEUX ON posture tab: joint sliders for both arms, the pose view, and status and system log on the left](./01.jpg)

![The DEUX ON drive tab and expression tab](./02.jpg)

DEUX ON is the operations console that handles the robot's posture, movement, and expression on one screen. Its users are the engineers bringing the robot up, on-site operators, and remote pilots. Run state, connections, battery, lift height, the system log, and the emergency stop stay visible on the left, and three control modes are chosen at the top: on-screen, VR, and leader arm, where the robot's arms follow an arm the operator moves by hand. The posture tab moves the 14 arm joints and the hands with sliders, holds pose presets and compliance settings, which decide how softly the arms give way to outside force, and shows the robot's pose in 2D and 3D. The drive tab covers the joystick, wheel steering, and lift height; the expression tab covers faces, sounds, and volume.

A few rules were set in moving it from a developer tool to a product screen. While VR or the leader arm has the robot, on-screen control is locked, but stop and mode switching stay open at all times: this screen must never lose its way to stop the robot. The lock is announced by the robot status badge in the left panel, and the button that clears it sits there too. An in-body notice banner was tried twice and removed twice, because every time a lock engaged it pushed the tabs and the whole screen down. Colors were reset around safety: red is reserved for the emergency stop alone, faults and input errors are orange, normal is green. The developer screen's own color coding was deliberately not followed. Start and stop apply to the whole robot, not to the tab in view.

## IMPLEMENTATION

The faces were produced as GIF and MP4 and handed over together with the vocabulary database; the robot's display plays them as MP4. The Robot Intelligence team wired the face-and-sound mapping and the demo voice lines to controller buttons.

DEUX ON is written in React and TypeScript, and the 3D pose view renders the robot's URDF model with three.js. It deploys to the robot's isolated on-site network without internet, with the backend address set in a single config file. The screen's history lives in the PRD change log, and the repository keeps a record of changes per session.

## IMPACT

In the July 2026 product film and the August Robot Building Solution demos and press interviews, DEUX greeted people with these faces, sounds, and voice. The control screen that began as a developer tool is now a product screen managed by the UX part.
