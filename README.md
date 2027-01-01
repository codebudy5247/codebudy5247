<p>
<a href="https://www.linkedin.com/in/aditya-shekhar-937974166"><img src="assets/hero.svg" width="100%" align="top" alt="Aditya Shekhar, Full Stack / AI Engineer. I build web products and LLM systems with checks in the path: approval before an agent acts, validation before output ships, and one winner when two requests race."></a><a href="https://github.com/codebudy5247/macpulse"><img src="assets/macpulse.svg" width="100%" align="top" alt="macpulse: Mac monitoring, with an assistant that asks before it acts. You ask, Claude picks a tool, you approve, the tool runs. With no answer, the action is declined."></a><a href="https://github.com/codebudy5247/content-studio"><img src="assets/content-studio.svg" width="100%" align="top" alt="content-studio: a research-to-post pipeline that rejects missing or unknown citations. Research, draft, citation check with one retry, your review, then saved to Notion."></a><a href="https://github.com/codebudy5247/ai-interview-coach"><img src="assets/ai-interview-coach.svg" width="100%" align="top" alt="ai-interview-coach: spoken interview practice with scored feedback. Local Whisper transcription, then Azure OpenAI, with Gemini as the fallback."></a><a href="https://github.com/codebudy5247/event-booking-api"><img src="assets/event-booking-api.svg" width="100%" align="top" alt="event-booking-api: ticket booking that cannot oversell. Two requests reach one atomic check; one is booked and the other is told it is sold out."></a>
</p>

**Open to full stack and AI engineering roles.** Reach me by [email](mailto:a.shekhar5247@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/aditya-shekhar-937974166). Select any project above to open its code.

<details>
<summary><b>How the four projects work</b></summary>
<br>

**[macpulse](https://github.com/codebudy5247/macpulse):** the assistant's tools run on an MCP server over stdio. Actions that change the system need approval over a Unix socket. Alerts use hold times, hysteresis and cooldowns to avoid repeats.

**[content-studio](https://github.com/codebudy5247/content-studio):** each step is a separate model session with its own tool allowlist, JSON schema and cost limit. The server checks citations and feeds any error back for one retry. A semaphore caps concurrent sessions.

**[ai-interview-coach](https://github.com/codebudy5247/ai-interview-coach):** retries follow the wait time the API asks for before switching provider. An evaluation script scores feedback for accuracy, actionability and hallucination on a 24-case dataset.

**[event-booking-api](https://github.com/codebudy5247/event-booking-api):** one atomic MongoDB update checks availability and reserves tickets, which are released if the booking then fails. Notifications run in a separate BullMQ worker. Email delivery is stubbed.

</details>

## Client work

<p>
<a href="https://www.rentmyride.ae/"><img src="assets/rent-my-ride.svg" width="49%" alt="Rent My Ride, a luxury car rental marketplace in Dubai"></a>
<a href="https://ebioro.com/en/"><img src="assets/ebioro.svg" width="49%" alt="ebioro, money transfer and multi-currency wallets"></a>
<a href="https://twistbooth.com/"><img src="assets/twistbooth.svg" width="49%" alt="Twistbooth, AI photo and video styles from your own photo"></a>
<a href="https://alivepilot.com/"><img src="assets/alivepilot.svg" width="49%" alt="AlivePilot, Instagram DMs triggered by comment keywords"></a>
</p>

Rent My Ride is built with React, Redux Toolkit and Tailwind CSS. ebioro uses React, Ionic, NestJS and PostgreSQL.

## Tech stack

<img src="assets/tech-stack.svg" width="100%" alt="Tech stack. Frontend: React, Next.js, TypeScript, Tailwind CSS, React Native. Backend: Node.js, Express, NestJS, Python, FastAPI, tRPC. AI and LLM: Claude, OpenAI, Gemini, MCP, tool use, evals. Data: PostgreSQL, MongoDB, Redis, Prisma, BullMQ. Cloud: AWS, Docker, GitHub Actions.">

<details>
<summary><b>Full list as text</b></summary>
<br>

- **Frontend:** React, Next.js, TypeScript, Tailwind CSS, Redux Toolkit, React Native, Ionic
- **Backend:** Node.js, Express, NestJS, Python, FastAPI, REST, tRPC
- **AI and LLM:** agents and tool use, MCP, structured output, evaluation, Claude, OpenAI, Gemini, Whisper
- **Data and messaging:** PostgreSQL, MongoDB, Redis, Prisma, BullMQ
- **Cloud and delivery:** AWS, Docker, GitHub Actions

</details>

For a full Next.js codebase, see [PROTO](https://github.com/codebudy5247/PROTO), a store with tRPC, Prisma and Razorpay payments.

<img src="https://streak-stats.demolab.com/?user=codebudy5247&background=14323F&border=14323F&stroke=2C5363&ring=F4B63F&fire=F4B63F&currStreakNum=EAF2F3&sideNums=EAF2F3&currStreakLabel=F4B63F&sideLabels=EAF2F3&dates=A9C2C9&border_radius=0&card_width=840" width="100%" alt="GitHub contributions, current streak and longest streak for codebudy5247">
