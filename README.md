<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/phillippesantana/)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@phillcode)

</div>

```console
$ whoami
Phillippe Santana
Backend engineer. TypeScript, Node.js, Postgres.
Curitiba, Brazil (UTC−3). Remote, overlapping with the Americas.

$ uptime
17 years shipping SaaS, usually as the only engineer or the one leading a small team.

$ cat ~/now.md
Sole engineer at Kalama (formerly SMS Reminder), appointment reminders by text for small businesses.
I own the platform end to end: Postgres, background jobs, provider failover, deploys, on-call.

$ ls ~/building
resend-ledger/        Resend webhooks in, queryable state out, missed events recovered
ai-led-engineering/   the agent skills I build with
```

### How I build

Agents write the code; I own everything around it. That's the spec, the design, the skills that tell the models which patterns to use and which to avoid, and the evidence that it works. Every change gets adversarial reviews of the plan and the code, then unit, integration and end-to-end tests. Then an agent tests it by hand and brings back screenshots. I review at the level of decisions and evidence.

Vibe coding leaves the outcome to chance. This decides it up front, in specs and planning documents, and then checks that the code matches.

### What I'm building

[Resend Ledger](https://github.com/phillippelevidad/resend-application) keeps a correct record of your Resend email events. Webhooks arrive twice, out of order, in bursts, and sometimes not at all. Ledger stores each one once, works out what's true about every email and recipient right now, and goes back for the events your endpoint missed. One contract sits behind a CLI, an SDK and an MCP server. It runs on AWS against a real Resend account, and I'm building it in the open, entirely with AI-led engineering, to show the method.

TypeScript · Hono · Drizzle · Postgres · AWS CDK · Lambda · SQS

### Before this

Co-founder and CTO of Ideia no Ar (2013 to 2023), a multi-tenant platform used by hundreds of small businesses. I hired and led a team of 9 and stayed hands-on. I also built the internal CLI our developers and support team used to create, deploy and update each client's isolated AWS environment, one at a time or all at once.

I used to teach NestJS on YouTube, in Portuguese. The code from those videos is in the `phillcode-*` repos.

### Stack

[![Stack](https://go-skill-icons.vercel.app/api/icons?i=claude,ts,nodejs,nestjs,hono,postgres,drizzle,redis,aws,react)](https://github.com/LelouchFR/skill-icons)
