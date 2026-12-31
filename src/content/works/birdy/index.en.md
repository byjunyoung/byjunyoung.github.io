---
title: "Birdy"
subtitle: "A paper-based messaging device for family communication with older adults"
result: "Six families exchanged 1,652 messages in three weeks"
org: "UNIST"
year: "2021"
role: "Lead Researcher"
responsibilities: ["Research", "Product Design", "Prototyping", "Project Management"]
with: "김나눔, 윤혜정 (Research Assistants)"
keywords: ["digital divide", "assistive technology", "inclusive design", "IoT"]
link: { label: "Master's Thesis", url: "https://scholarworks.unist.ac.kr/handle/201301/73574" }
tags: ["Research", "Product Design", "Prototyping", "Project Management", "Fusion 360", "3D Printing", "Arduino", "Raspberry Pi"]
kind: case-study
cover: ./cover.jpg
loop: "/media/works/birdy/loop.mp4"
order: 5
draft: false
---

## PROBLEM

Older adults and other users with low digital literacy struggle with messengers because of complex UI layouts, small buttons, and multi-level menus. As a result, they lose touch with family and society or miss information they need.

That leaves the phone, and a call needs both people to be free. Parents and grandparents hesitate to call in case they interrupt work or study, and their busy children and grandchildren often can't pick up.

## APPROACH

![Diagram of a parent or grandparent's Birdy linked through Telegram to a child or grandchild's phone: cards go out, and text, photos, and stickers come back](./01.jpg)

![Renderings of the stand, wall-mounted, and tabletop types, early sketches of the tabletop type, and the three finished units](./25.jpg)

We designed Birdy, a dedicated device used in place of a smartphone. As lead researcher, I worked with two research assistants through the following steps.

1. **User research:** Through a literature review, task analysis, and user interviews, we found where users with low digital literacy get stuck and what they want.
1. **Product design:** From the research, we shaped a design that mixes analog elements like paper with hands-on controls, and sketched the first concept.
1. **Prototype build and testing:** We built three working prototypes and ran a three-week field test with six family pairs, chosen from 15 that applied. Birdy went into the homes or workplaces of parents and grandparents aged 52 to 88, while their children and grandchildren, who lived elsewhere, kept using their own smartphones.
1. **Data analysis:** We interviewed each participant five times, before, weekly during, and after the test, and analyzed the interviews with the message logs to see what Birdy changed.

We started with three forms. The stand type could come close to the mailbox the older generation grew up with, but it was awkward to live with day to day, so we dropped it. The wall-mounted type could use a large display but left nowhere to write, so we dropped that too. The tabletop type remained. It shares the desk with the paper and the pen, and it is easy to move.

For showing the message we also considered a thermal printer. Receiving the message on paper would have been the more analog experience, but we chose a display. In a conversation where short messages come and go quickly, a screen is better for taking in the order and the context, and reloading paper would have been one more barrier for older users.

The paper itself took work. A round card is easy to feed into the device but leaves little room to write; a square one is the opposite. So we made it a square with rounded corners, at 66 mm, a little smaller than a sticky note, so that messages stay short by themselves.

## SOLUTION

![A hand writing a message on a round-cornered paper card](./02.jpg) ![Inserting the written card into the slot on top of Birdy, with the emoji card box beside it](./03.jpg) ![Pushing a card into the Birdy body](./04.jpg)

![Close-up of the round-cornered slot the card goes into](./06.jpg) ![Hands leafing through emoji cards printed with a heart and faces](./05.jpg) ![The grandchild's phone thread, where the handwritten message arrives as an image](./07.jpg)

![Six scenes, from a grandchild's message arriving to a handwritten card reaching the phone, showing Birdy's light and display](./27.jpg)

<div class="embed"><iframe src="https://www.youtube-nocookie.com/embed/rN6kTZFpDJU?rel=0&modestbranding=1" title="Film showing how Birdy is used" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

Birdy is a tabletop messaging device for older adults. Handwriting on paper with a pen is the input, and that handwriting is what the family receives.

The screen shows one message at a time. Older adults can find it hard to handle several kinds of information at once, so the display carries messages and nothing else. Rather than making it as large as possible, we kept it close to the size of the paper card. LED light glowing through the translucent acrylic body shows whether a message came in or went out.

Birdy digitizes a message written on a 66 mm paper card and sends it. The texture and quirks of the writing still come through. Twenty emoji cards that come with the device add feeling. Ten are faces and 10 are pictures such as a heart or clapping hands, and each card comes back out after sending, so it can be used again and again.

A few buttons are all it takes. Physical buttons for paging and a simple screen cut the steps down. A new message appears by itself only when everything before it has been read. If unread messages remain, the screen stays as it is and the user pages through with the buttons, so none gets missed.

## IMPLEMENTATION

![Birdy's internal parts and an exploded rendering: control boards, stepper motor, camera with a ring LED, and the card path with an IR sensor](./12.jpg)

![Birdy's system diagram beside a see-through body: sensors and motor on the Arduino, camera and display on the Raspberry Pi, connected to Telegram](./13.jpg)

![Emoji card recognition trials: a barcode that was read and one that was not on the left, predictions from an early Teachable Machine trial on the right](./28.jpg)

Development ran along three tracks: hardware, software, and product design. The work is split across two boards: an Arduino Nano handles the IR sensor, the linear stepper motor, the ring LED, and the previous/next buttons, and a Raspberry Pi handles the camera, the display, and Telegram. When a card goes in, a wide-angle camera with a ring LED captures it in the narrow, dark interior. The Raspberry Pi brightens and sharpens the photo, masks it to the card's rounded-square shape, and sends it over Telegram. Replies come in on a separate loop that keeps checking Telegram, and text is rendered as an image for the display.

For emoji cards, I first tried telling them apart with barcodes, but the wide-angle camera distorted them too much to read reliably. So I trained Google Teachable Machine on the 20 emoji cards and treated a card as an emoji only when the model was more than 90% confident, sending it as a Telegram sticker. Handwriting isn't recognized as text; it goes as a photo, just as written.

State is carried by light. When a new message arrives the light blinks blue three times, it breathes blue while sending, and it turns green when the send is done. Paging past either end of the list briefly shows "This is the first message" or "This is the last message."

## PROTOTYPING

![An early foam-board mockup with a message on the display](./08.jpg) ![Testing the prototype at a monitor, the recognized handwriting showing on the device](./09.jpg)

![Parts laid out on the workbench: ring LED, boards, housings, and tools](./10.jpeg) ![Housing and handle parts made in several colors](./11.jpg)

The early mockup was foam board. After that I modeled the parts in Fusion 360, 3D-printed them, and CNC-machined the exterior. The field test used three working prototypes that differ only in color.

The center of the camera's view had to line up exactly with the center of the card, so every part was assembled with bolts and nuts. The cards are thick, weighty paper, and the slot is angled and colored so it is obvious where a card goes. The body is split in half: one side holds the electronics, the other the paper, pen, and emoji book. That ratio was chosen with older users' wariness of new devices in mind.

The code started in the Meemo repository. Thirty-seven dated versions, saved between February and July 2021, remain.

## IMPACT

![A field-test participant writing a message on a card at a desk](./18.jpg) ![Birdy on a table by the living-room window](./19.jpg) ![Birdy and its card box installed on a shelf in a participant's home](./20.jpg)

![Birdy and the emoji box on a chest of drawers](./21.jpg) ![A participant using Birdy on a wooden porch](./22.jpg) ![Birdy on a bedroom dresser](./23.jpg)

![Bar chart of messages in weeks 1 to 3 for each of the six families, stacked by parent and child generation](./15.jpg)

![When the parent and child generations of each family sent writing, emoji, and photos over the three weeks, with a total for each person](./16.jpg)

The six families exchanged 1,652 messages in three weeks. This is a recount of the original logs in 2026, so it differs slightly from the 1,627 in the thesis. The parents and grandparents sent an average of 2 to 12 a day, and five of the six sent cards on more than half of the days. Four families peaked in the first week, so some of this is the novelty of a new device. We did not measure how often they were in touch before the test, so we can't say how much contact increased.

Once they could send a message without worrying about interrupting, the conversations widened too. Conversations that had been limited to check-in calls came to include plans to go out and small things happening at home. One grandson, who had always been the one to ask how his grandmother was, said she now asks first.

Some families noticed a different tone in the handwriting. One daughter said her mother, who kept phone messages short, wrote on Birdy the way she normally talks. One grandson said he had never before heard the pet names and tone his grandmother used on her cards.

Parents and grandparents added drawings and symbols to convey feeling, and most of the children and grandchildren said they felt sincerity in the handwriting pressed carefully onto a small card. Some participants kept the paper messages to look at again.

## REFLECTION

![Presenting the study results](./24.jpg)

Birdy was the first time I went through every stage of getting a hardware product into a user's hands. I designed it, built prototypes, showed people how to use it, and collected feedback. Through all of it the device had to keep working and stay easy to use. Testing prototypes and fixing firmware over and over taught me that hardware and software have to be designed together. It was also the first project that made me think about designing with technology for a social problem.

Some limits remain. During the field test, errors sometimes kept a message from going out. We fixed them remotely right away, but the sudden errors flustered the parents and grandparents. Birdy supported conversation between two people, not a family group chat, and it could not send photos or voice.

In 2021 the goal was a messenger that people who struggle with smartphones could use easily. Going back over the records in 2026 changed my view a little. Voice input and AI now make sending a message easy too. What I would still keep from Birdy is that the writer's own hand and quirks come through, and that the cards stay in the home. If I built it again today, I would use AI to point out that the writing was cut off or to read a message aloud, but not to write the message for someone.
