<div align="center">

# Hey, I’m Guico.

**I build games and software, then stay close to the people who have to use them.**

Game programming · product-minded engineering · playtesting and production · visual storytelling

B.S. Computer Science (Games), USC · M.S. Computer Science student, Cal State LA

[Portfolio](https://suvnset.github.io) · [LinkedIn](https://www.linkedin.com/in/joshua-guico) · [Email](mailto:jshguico@gmail.com) · [Repositories](https://github.com/suvnset?tab=repositories)

</div>

My favorite moment in game development is the first playtest: someone meets a system I know by heart and sees something I never anticipated. Sometimes that reveals a bug; sometimes it points to a better idea. I like working in the space between the code, the team, and the person playing.

That curiosity has taken me from programming a collapsing desktop full of minigames to leading QA on a Steam release, and from game systems into tools, simulations, and product prototypes. Across those roles, I care about making the work understandable: clear ownership, repeatable evidence, and thoughtful handoffs.

## In progress

### [PlaytestIQ](https://github.com/suvnset/playtestiq) · Product builder and full-stack developer

I’m building an analytics foundation for small game teams that want to turn playtest observations into evidence for their next decision. I set the product direction, created the Next.js, React, and TypeScript app foundation, and modeled the data around projects, players, sessions, and events. The schema uses project-scoped API keys, external player and session identifiers, and flexible JSON event properties so different games can report useful signals without losing a shared structure. Local PostgreSQL runs through Docker Compose and Prisma.

The useful trade-off so far is flexibility versus queryability: event properties can vary by game, while the project, player, and session relationships stay explicit. PlaytestIQ is in active development; the repo shows the current foundation, not a finished public product.

[Source](https://github.com/suvnset/playtestiq) · [Build notes](https://suvnset.github.io/project.html?project=playtestiq)

### [Picknic](https://suvnset.github.io/project.html?project=accessible-food-customization) · Project lead and interaction prototype

Picknic explores a familiar problem in food ordering: a customer can often ask for a substitution in person, but an app may hide that choice behind a vague notes field. I led a five-person class team, set up our starter repository and interface shell, and organized work across research, menu rules, customization, dietary feedback, and checkout.

The portfolio prototype makes those ideas tangible with a fictional menu. It distinguishes a known ingredient match from missing ingredient information, prices substitutions, keeps changes independent across order lines, and asks for explicit customer approval when staff propose a replacement. It is a research and interaction prototype, not a restaurant integration or food-safety guarantee.

[Try the demo](https://suvnset.github.io/food-demo.html) · [Team starter repo](https://github.com/suvnset/accessible-food-customization) · [Case study](https://suvnset.github.io/project.html?project=accessible-food-customization)

## Selected work

<p align="center">
  <a href="https://suvnset.github.io/project.html?project=glorgos-microplastics-mine"><img src="https://suvnset.github.io/assets/glorgo/gmm-cover-landscape.jpg" width="32%" alt="Illustrated key art for Glorgo’s Microplastics Mine"></a>
  <a href="https://suvnset.github.io/project.html?project=parcel-guard"><img src="https://suvnset.github.io/assets/parcel-guard/delivery-demo.jpg" width="32%" alt="Parcel Guard Webots lockbox prototype during a delivery demonstration"></a>
  <a href="https://suvnset.github.io/project.html?project=deer-population-monitoring"><img src="https://suvnset.github.io/assets/deer-population-monitoring/drone-survey.jpg" width="32%" alt="Simulated drone survey looking across deer on Catalina Island terrain"></a>
</p>

### [Glorgo’s Microplastics Mine](https://suvnset.github.io/project.html?project=glorgos-microplastics-mine) · QA lead

On a USC Games project with nearly 80 contributors, I coordinated QA, organized bug triage, captured issues during biweekly faculty reviews, and worked with engineering and usability to turn player friction into actionable fixes. I also built a Python Discord bot that made bug reporting and status checks easier to use inside the team’s existing communication flow. The game shipped on Steam, and the project taught me how much quality depends on making evidence clear and useful to other disciplines.

[Steam](https://store.steampowered.com/app/4246790/Glorgos_Microplastics_Mine/) · [Case study](https://suvnset.github.io/project.html?project=glorgos-microplastics-mine)

### [Parcel Guard](https://suvnset.github.io/project.html?project=parcel-guard) · Project and integration lead

With a three-person team, I led planning and integration for a Webots single-parcel lockbox simulation. We treated “delivered” as a verified state: parcel present, door closed, and bolt engaged. I helped define the end-to-end scenarios, aligned the simulator, controller, and control panel, and coordinated the demo, presentation, and report. The team’s evaluation covered 10 scenario groups with 28 assertions; a separate dual-restart trial checked that a queued alert survived a dropped acknowledgement. I’m careful to describe these as simulation results, not physical security validation.

[Team source and setup](https://github.com/joejimenez-lab/parcel-guard-webots) · [Walkthrough video](https://suvnset.github.io/assets/parcel-guard/final-demonstration.mp4) · [Case study](https://suvnset.github.io/project.html?project=parcel-guard)

### [Deer Population Monitoring](https://suvnset.github.io/project.html?project=deer-population-monitoring) · Deer behavior and drone sensing developer

I built deer behavior states, recognition-based drone tracking and recording, plus a simulated thermal renderer and heat-candidate detector for a shared Webots survey environment. My teammates worked on the Catalina terrain and patrol, RGB YOLO integration, trained model artifacts, and a separate dashboard prototype. We compared sensing paths in the same repeatable world, then I explored offline ways to link sightings across passes. Thermal imagery here is synthesized, and the work is a survey prototype rather than a validated population estimate.

[Team repo](https://github.com/Martinez474/DeerPopulationMonitoring) · [Survey replay](https://suvnset.github.io/assets/deer-population-monitoring/survey-replay.mp4) · [Case study](https://suvnset.github.io/project.html?project=deer-population-monitoring)

## Game development

- **[Open Your Browser](https://suvnset.github.io/project.html?project=open-your-browser)** — Gameplay programmer on an Open Alpha Unity game about a college applicant trapped in a collapsing computer. I contributed to core game logic, RAM pressure, scene flow, and a cookie rhythm minigame timed to music. [Case study](https://suvnset.github.io/project.html?project=open-your-browser)
- **[Earthline Protocol](https://suvnset.github.io/project.html?project=earthline-protocol)** — Gameplay programmer on an IndieCade Climate Jam tower-defense game. I worked on playable logic for towers, waves, UI feedback, and the climate-pressure loop. [Play on itch.io](https://ibrower.itch.io/earthline-protocol)
- **[Neuromancer](https://suvnset.github.io/project.html?project=neuromancer)** — Programmer on an Open Alpha cohort game about an evil wizard counseling defeated minions. I helped plan modular Unity systems and connect menus, scenes, dialogue, and progression.
- **[Scythe of Sidereal](https://suvnset.github.io/project.html?project=scythe-of-sidereal)** — Game developer on a two-person Unity team, working on combat and character systems for a supernatural action game. [itch.io project](https://suvnset.itch.io/scythe-of-sidereal)

## How I work

- **Make the state observable.** Whether it’s a lockbox, a playtest session, or a game mechanic, I try to make it clear what happened and why.
- **Give teams usable evidence.** Repro steps, recordings, structured events, and clear status are more helpful than a vague “it broke.”
- **Keep the handoffs intentional.** I enjoy translating between engineering, design, QA, production, and the people using the result.
- **Show the real stage of the work.** I label prototypes and in-progress builds honestly, and use releases, repositories, and case studies as proof where they exist.

## Tools I reach for

**Code and systems:** C++, C#, Python, TypeScript, JavaScript, SQL · Unity · Unreal Engine · Webots  
**Web and data:** Next.js · React · Node.js · PostgreSQL · Prisma · Docker  
**Team and product:** Git · Perforce · Jira · playtesting · QA and bug triage · interface prototyping  
**Visual practice:** Figma · Adobe Creative Suite · photography · graphic design

## Outside the build

I’ve served as president of USC’s Makers of Entertaining Games Association, designed for esports, and written and directed [PACN: Pamana](https://suvnset.github.io/project.html?project=pacn-pamana) with Troy Philippines. I also photograph people and places, and follow competitive games with the kind of attention usually reserved for patch notes. Those experiences keep me interested in how groups make things together, and how the details of that work reach someone on the other side of a screen.

If you’re building a game, a tool for creators, or software that needs both technical care and a human point of view, [I’d love to connect](https://www.linkedin.com/in/joshua-guico).
