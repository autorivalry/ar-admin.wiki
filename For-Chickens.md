> A Pig and a Chicken are walking down the road.
The Chicken says: _"Hey Pig, I was thinking we should open a restaurant!"_
Pig replies: _"Hm, maybe, what would we call it?"_
The Chicken responds: _"How about 'ham-n-eggs'?"_
The Pig thinks for a moment and says: _"So you will contribute, but I'll be committed?"_

~ [Chicken & The Pig Fable. Please **read more**.](http://www.agilejedi.com/chickenandpig)

On Agile projects the term Pig has come to describe all the developers, designers and testers who commit to the actual work. The term Chicken is applied to everyone else who make intellectual contributions but do not commit to any work.

**!!! ATTN: Chickens and Pigs are on either end of a spectrum, with a chicken on one side, and a pig on the other. In-between you are a "picken."**

**Product management** is an organizational lifecycle function within a company dealing with the planning, forecasting, and production, or marketing of a product or products at all stages of the product lifecycle.

Or in other words, product management is the process of prioritizing scare resources to satisfy the unlimited wants of an organization and it's clients. 

At Auto Rivalry, we use different methodologies and tools to handle product management. Some of those methodologies include: **Design Thinking** (also known as **Lean Startup Methodology**), **Kanban**, **User Stories**, **Agile**. Some of those tools include **Git/GitHub** (this site), **Waffle.io**, and **Slack**. 

I will attempt to cover the role that all of these tools play, and how to use them.

## Waffle.io 

> Developers that work in a vacuum are frustrating to PMs (product managers) and other stakeholders. Transparency is critical. 

~ Jordan Skole (11/19/15)

Waffle is a product management tool, that catagorizes _GitHub Issues_ into a _Kanban_ style of working, and to include a simple "burndown" style of resource forecasting. 

In other words, it shows you at a glance:

- What issues are being worked on right now
- Who is working on what issue right now
- How long will the current issue take to complete (estimate)
- How long did previous issue _actually_ take to complete (actual)
- What issues are going to be worked on next
- How long will the next issues take to complete
- What issues are a part of a specific milestone (group of issues)
- When is that milestone due
- How much time is left to complete all the issues in a milestone
- What work needs to be done to complete an issue
- What user needs this issue to be completed

It uses a Kanban style of organization to display this information. If you have used Trello before, then you are already familiar with Kanban. 

> Kanban (かんばん?) (literally signboard or billboard in Japanese) is a scheduling system for lean and just-in-time (JIT) production.[2] Kanban is a system to control the logistical chain from a production point of view, and is an inventory control system. Kanban was developed by Taiichi Ohno, an industrial engineer at Toyota, as a system to improve and maintain a high level of production. Kanban is one method to achieve JIT.

~ [Wikipedia](https://en.wikipedia.org/wiki/Kanban)

### How to Use Waffle To...

#### ...Login

Waffle uses GitHub OAuth to login. That means that you will need a GitHub account in order to login. 

#### ...Understand Information

Waffle is a grid of cards, organized in columns and rows. A card is an issue (a feature or bug) that needs to be resolved. 

Cards move from column to column, as they are being worked on. They move from right to left starting at "Backlog" to "Ready" to "In Progress" to "Done".

**!! If a card is "In Progress" it is being worked on.**

![Waffle Cards](http://i.imgur.com/5XAmNka.png)

Cards also have a lot of metadata associated with them, like who is doing the work, how long it will take, and what type of work is it. 

![Reading a Waffle Card](http://i.imgur.com/PDL4TjB.png)

#### ...Create an Issue

"Issues" are small features/bugs that need to be worked on, to keep stakeholders happy. You can think of them as "work orders." This could mean that something is broken and needs to be fixed (label `type: bug`) or it could be a feature that we need to roll out (label `type: enhancement`).

Issues have some meta data associated with them as well. Issues always should have Labels, sometimes belong to Milestones, and sometimes have Comments.

**Labels:** There are a few special labels that are automatically applied based on the Waffle column an Issue is currently in (Ready, In Progress, etc...). 

**Comments:** Sometimes more information might be needed in order to properly complete an issue. If this is the case, then discussion should take place **as it relates to only that issue** in the comments of that issue. Once the scope of the issue is clearly understood (it has been "spec"-ed) then it can move into the "Ready" column. 

**!! ATTN: It is _completely_ appropriate to leave a comment in an issue requesting more clarity.** Sometimes pigs, in an attempt to work very quickly, create issues in "shorthand." This can create some of the opaqueness we are attempting to avoid. 

**Milestones:** Issues by nature, should be kept small, so that all chickens (stakeholders) can stay up to date on progress forward. If an issue takes 8 hours or more, it should be considered a Milestone, and broken up into several smaller issues.

Milestones may also relate to a chronological event, like a meeting with a client. In order to plan for that meeting, it is helpful to scope how many "work-hours" are available prior to that meeting, and use that to allocate those hours towards the issues one can "afford." This helps the team prioritize issues and set reasonable expectations. 

Consider the following example: _There is likely only 18 hours MAX* available for work in a week. There are 4 issues, each "spec"-ed, with 6-hour time estimates each. That means that we can only afford to complete 3 issues prior to the meeting next week._

* Not sustained week over week. Only for special occasions to meet deadlines.

**Titles:** All issues, especially client-requests need to be created using the following format:

_As a `type of user` I (want/need) to accomplish `objective`_

That is because there are many ways to accomplish the same objective, and not all of them have the same cost. If people didn't realize this, then we would have 300 horse carriages, instead of 300 hp cars. 

## GitHub

Coming soon...

## Slack

Coming soon...

## To Do

- [ ] Read [Maker's Schedule, Manager's Schedule](http://www.paulgraham.com/makersschedule.html)
- [ ] Read [Chickens & Pigs Anecdote](http://www.agilejedi.com/chickenandpig)
- [ ] Read [Design Thinking Wikipedia Article](https://en.wikipedia.org/wiki/Design_thinking)
- [ ] Read [Lean Startup Wikipedia Article](https://en.wikipedia.org/wiki/Lean_startup)
- [ ] Create a [GitHub Account](https://github.com/join)
- [ ] Subscribe to the [ar-admin](https://waffle.io/autorivalry/ar-admin/join) waffle board
- [ ] Subscribe to the [ar-render](https://waffle.io/autorivalry/ar-render/join) waffle board
- [ ] Ask (at least) 1 question to clarify something that doesn't make sense on an open issue
- [ ] Create (at least) 1 GitHub issue (for a real feature request) using Waffle, and tag @jordanskole