---
title: "Yundok"
subtitle: "An e-book app for reading alone the way a book club reads"
year: "2026"
stack: "React, Vite, shadcn/ui, Supabase, Claude API"
status: "Live"
links: [{ label: "Site", url: "https://byjunyoung.github.io/yundok/" }]
cover: ./cover.png
loop: /media/playground/yundok/loop.mp4
order: 0
draft: false
---

Yundok is an e-book app for reading alone the way a book club reads. You pick three AI persona members for each book, and they read as far as you have, leaving underlines and opinions.

I like book clubs and [ran one for several years](/en/activity/hux), and running one takes a lot of energy. I had always wanted a platform that keeps what a book club gives you without that cost. The plan I wrote this March was an app for groups of people, and it bothered me that nothing would start unless people showed up. Once agents became good enough, I changed it so that someone else's underlines are there from day one, even if you read alone.

The first thing I settled was the order. I read first, and the members speak after. While I read, their underlines and opinions stay hidden, and they open only when I press "Close the Book." If I see someone else's interpretation while I'm still reading, my own thinking gets pulled toward it. This comes from how I ran the book club, where everyone wrote their questions first and we revealed them all at once. The one exception is asking for a hard sentence in plain words, which works right away even while reading.

![Choosing members, a page with an underline, and the screen where three members read after the book is closed](./01.png)

At first you pressed "Done reading" at the end of every chapter, and I changed that after actually using it. Now you turn pages freely, and when you close the book the members' notes cover everything from where you last closed it to where you are today. They finish reading even if you quit the app after closing the book.

What the members leave is collected in the Yundok Session. You can sort it into sentences several of us underlined, sentences only you passed over, and sentences the members disagreed on. When you open the book again, their faces sit at the end of those lines.

![The Yundok Session, the thread on one passage, and a page with member faces at the ends of lines](./02.png)

I made the screens look like a book. Titles and quotes are set in a serif face, and lines divide the page instead of boxes. I tried speech bubbles for the members' writing and took them out because they looked too much like AI. Now it is the quoted sentence, then a face, a name, and the text. The logo and the member faces are a lasso drawn in one brushstroke with two eyes.

Users reading the same book can ask to read together. Once accepted, each sees the other's underlines and comments in the text and in the session. Here too, what the other person left opens only up to where you have read. You can upload your own ePub or pick from the library, which holds more than 350 public-domain books. English books can be read in translation.

It is in Early Access for now, with invitations going to people who joined the waitlist. A lot is still rough, and I fix things as feedback comes in.

> The comments by "달팽이" in the screenshots were written for the demo.
