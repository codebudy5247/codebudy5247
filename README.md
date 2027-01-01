# Aditya Shekhar

**Full Stack / AI Engineer** · India · Open to work

I have been building web and mobile products since 2021, mostly with React, Next.js, Node.js and TypeScript. My recent work is LLM systems in Python and Node: agents that need approval before they act, pipelines with checked output, and evaluation of model responses.

[LinkedIn](https://www.linkedin.com/in/aditya-shekhar-937974166) · [Email](mailto:a.shekhar5247@gmail.com)

---

## Selected projects

### [macpulse](https://github.com/codebudy5247/macpulse)
macOS monitoring with a terminal dashboard, a menu-bar app, threshold alerts and a voice-driven agent.

- The agent's tools run on an MCP server over stdio. Actions that change the system need approval, sent over a Unix socket, and are declined if nobody answers.
- Alerts fire only after a condition has held for a set time, then use hysteresis and a cooldown to avoid repeat notifications.
- Wake-word detection runs on the device.

`Node.js` `Swift` `Python` `MCP` `Claude API`

### [content-studio](https://github.com/codebudy5247/content-studio)
A research-to-post pipeline in which each post has to cite sources fetched during the run.

- Each step is a separate model session with its own tool allowlist, JSON schema and cost limit.
- The server checks citations. A post that cites an unknown source is rejected, and the error is fed back for one retry.
- A backend semaphore caps concurrent sessions, and progress streams to the UI over SSE.

`Python` `FastAPI` `React` `TypeScript` `Claude Agent SDK`

### [ai-interview-coach](https://github.com/codebudy5247/ai-interview-coach)
Records a spoken interview answer, transcribes it locally and returns structured feedback.

- Azure OpenAI is the primary provider and Gemini the fallback. Retries follow the wait time the API asks for.
- An evaluation script uses a model as judge to score feedback for accuracy, actionability and hallucination, with a 24-case dataset.
- Transcription uses Whisper on the local machine.

`Python` `FastAPI` `React` `Whisper` `Azure OpenAI` `Gemini`

### [event-booking-api](https://github.com/codebudy5247/event-booking-api)
A REST API for events and ticket booking, built to avoid overselling.

- One atomic MongoDB update checks availability and reserves tickets. They are released if the booking then fails.
- Notification jobs run in a separate BullMQ worker with exponential backoff and graceful shutdown. Email delivery is stubbed.

`Node.js` `TypeScript` `Express` `MongoDB` `Redis` `BullMQ` `Docker`

**Also:** [PROTO](https://github.com/codebudy5247/PROTO), a Next.js store with tRPC, Prisma and PostgreSQL. Razorpay payment signatures are verified on the server.

## Client work

- **[Rent My Ride](https://www.rentmyride.ae/):** luxury car rental marketplace in Dubai. React, Redux Toolkit, Tailwind CSS.
- **[ebioro](https://ebioro.com/en/):** fiat and crypto wallets with international transfers. React, Ionic, NestJS, PostgreSQL.

## Technical focus

| Area | Tools |
| --- | --- |
| Frontend | React, Next.js, TypeScript, Tailwind CSS |
| Backend | Node.js, Express, NestJS, FastAPI, REST, tRPC |
| AI / LLM | Agents and tool use, MCP, structured output, evaluation, OpenAI, Claude, Gemini |
| Data and messaging | PostgreSQL, MongoDB, Redis, Prisma, BullMQ |
| Cloud and delivery | AWS, Docker, GitHub Actions |

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=codebudy5247&theme=github-dark-blue&hide_border=true">
  <img alt="GitHub contribution summary for codebudy5247" src="https://streak-stats.demolab.com/?user=codebudy5247&hide_border=true">
</picture>
