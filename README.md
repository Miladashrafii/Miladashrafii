# Milad Ashrafi

**QA Lead** — Bimebazar · Tehran

I stand up the quality function in places that do not have one yet: strategy, hiring, cases, and automation that product and engineering can trust. Nine years across ride-hailing, q-commerce, fintech, SaaS, and insurance.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/milad-ashrafi)
[![Email](https://img.shields.io/badge/miladgmil@gmail.com-171717?style=flat-square&logo=gmail&logoColor=white)](mailto:miladgmil@gmail.com)
[![GitHub](https://img.shields.io/badge/Miladashrafii-171717?style=flat-square&logo=github&logoColor=white)](https://github.com/Miladashrafii)

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Xray](https://img.shields.io/badge/Xray-0052CC?style=flat-square&logo=jira&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Appium](https://img.shields.io/badge/Appium-662D91?style=flat-square&logo=appium&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### What I specialize in

- **QA leadership and organization design.** I join where quality has no home yet and build it: the operating model, roles, hiring bar, onboarding, and the working agreement with product and engineering. Done at Bimebazar, Bittsi, and Digikala.
- **Test strategy and architecture.** Risk-first, multi-layer plans that decide what to test where (API, UI, end to end) and what to leave out. Used for a full backend/frontend rewrite shipped with production leakage under 5%.
- **Automation that people trust.** Playwright end-to-end suites for critical journeys, Postman collections and API checks ahead of client work, and regression suites that stay maintained instead of rotting.
- **Test management and traceability.** Step-by-step cases in Xray, TestRail, and Zephyr, one defect flow in Jira, and reporting that gives QA, development, and product the same picture. Structured coverage went from about 20% to over 90%.
- **Mobile and device infrastructure.** Real-device labs and the tooling around them: ADB, scrcpy streaming, Appium, WebDriverAgent, device leasing for CI, and clean-state resets between sessions. See DeviceFarmz below.
- **AI-assisted testing.** Prompt-driven test generation and execution (Melman), AI-drafted cases, and natural-language queries over device inventories. Treated as engineering problems with tests, not demos. The public rule is [QA Brief](https://github.com/Miladashrafii/qa-brief): a model may narrate a run, and it does not file the defect or make the release call.
- **Regulated and high-traffic domains.** Banking, insurance, fintech, ride-hailing, and q-commerce: where defects cost money and release discipline matters.

### Open source

| Project | Stack | What it is |
|:--|:--|:--|
| [**QA Brief**](https://github.com/Miladashrafii/qa-brief) | `JavaScript` | A release desk for Playwright. It runs a catalog of checks, files a product defect only when an assertion fails, and computes ship, conditional, hold, or inconclusive. |
| [**DeviceFarmz**](https://github.com/Miladashrafii/devicefarmz) `v1.0.0` | `TypeScript` | A self-hosted device farm. Control real Android phones (iOS experimental) from the browser with live H.264 screen streaming, and run automation against them. |
| [**TestTick**](https://github.com/Miladashrafii/TestTick) | `TypeScript` | A modern test case management system in the spirit of TestLink, with Persian RTL support, CI integration, and an API. |

**QA Brief**

- The catalog is the oracle. Each automated title starts with its case id, so a result that cannot be traced cannot ship.
- Only an assertion failure becomes a product defect. A dead environment or a locator that never resolves stays off the defect ledger. A critical check with no result is inconclusive.
- A later green run does not close the record. A person closes it, and only after a stable retest. If that assertion fails again, the record reopens.
- An optional narration may restate the brief. It cannot cite an unknown id or argue for a different call. The release path does not need a model.
- The same suite proves the sequence on a loopback board: a healthy build ships, a defective build holds, a green retest stays conditional, and a confirmed retest ships. GitHub Actions runs that sequence.

**DeviceFarmz**

- Remote control from the browser: live screen over H.264 (scrcpy + WebCodecs) with a screenshot fallback, touch and typing, shell, logcat, APK install, file explorer
- Built for teams and CI: device leases with TTL and heartbeat, an Appium gateway, API tokens, signed webhooks, and a `devicefarmz ci run` command for pipelines
- Safe reuse: phones are cleaned (force-stop, clear data, or uninstall) between sessions, with groups, booking windows, and quotas
- Auth and recording: OIDC and LDAP sign-in, roles, session recording (video plus device log)
- Built-in simulator so the whole product runs without hardware; 41 automated tests, including protocol-level mocks for adb, WebDriverAgent, OIDC, and LDAP

**TestTick**

- Familiar TestLink concepts (projects, suites, cases, plans, builds, executions, requirements) with a faster UI, dark mode, and keyboard-driven execution
- English and Persian with correct LTR and RTL layouts
- Automation results land next to manual runs: JUnit XML ingest mapped by automation key, plus flaky-test and regression insights
- REST and GraphQL APIs, CSV, JSON, XLSX, and TestLink XML import and export, review workflow, and exploratory sessions
- Next.js, React, TypeScript, Prisma, and Auth.js

### Experience
**[Bimebazar](https://bimebazar.com)** — QA Lead — Senior QA Engineer  
Sep 2025 — Present · Tehran · Insurance

- Built the QA organization from scratch: test architecture, process, and the contract with product and engineering
- Hired and scaled the team from **1 junior to 5 senior engineers**; mentored, set the bar, and kept the function lean
- Raised structured coverage from about **20% to over 90%** in Xray with step-by-step cases
- Led Playwright automation for critical journeys and a multi-layer strategy for a full backend/frontend rewrite — the largest release in company history — with production leakage **under 5%**
- Standardized defect management, reporting, and follow-up so QA, development, and product work from the same picture
- Researching **AI agents for testing** and the next maturity step: performance and load. Building **Melman**, a prompt-driven studio for Playwright generation and execution, and [**QA Brief**](https://github.com/Miladashrafii/qa-brief), the public release desk where a model does not own the call

**Bittsi** — QA Lead  
May 2025 — Sep 2025 · Remote · California · SaaS

- Designed test architecture and QA strategy with the CTO and founders
- Stood up Jira for defects and Xray for case management; wrote step-by-step cases and started a Playwright end-to-end framework
- Defined roles, hiring, onboarding, and how QA works with product and engineering

**Digikala Q-Commerce** — QA Lead — Senior QA Engineer  
Dec 2023 — May 2025 · Tehran

- Built a QA function from zero to a standard operating team: case design, mentoring, and release discipline
- Owned test design with product and design, Zephyr execution, Jira defect flow, and go-to-market quality checks
- Set procedures, reviewed QA reports, and unblocked quality issues before deploy

**Tosan** — Senior Software Test Engineer  
May 2023 — Dec 2023 · Tehran · Banking

- Broke down technical and business requirements, product architecture, and risk before writing tests
- Designed scenarios from standard test methodologies; automated where it paid off
- Executed, reported, and drove defects to root cause inside a regulated delivery cycle

**[Snapp!](https://snapp.ir)** — Senior Software Test Engineer  
Jan 2018 — Mar 2023 · Tehran · Ride-hailing

- Functional and integration testing; backend API testing with Postman before client implementations
- Automated Postman collections, maintained the regression suite, and documented cases and plans in TestRail
- Owned the staging environment on OKD; estimated effort and wrote sprint test plans
- Worked defects to root cause with the QA chapter and engineering; kept technical notes in Confluence under Scrum

**Ministry of Science, Research and Technology** — Product Manager  
Jan 2016 — Jan 2018 · Tehran

- Product owner for the Faculty Recruitment Center’s electronic archive: requirements, priorities, and operator quality during a physical-to-digital migration

### Also on my GitHub

Forks I keep for reference: [awesome-playwright](https://github.com/Miladashrafii/awesome-playwright) (curated Playwright tools and projects) and [cryptometer](https://github.com/Miladashrafii/cryptometer) (real-time crypto analytics with charting and a trading-system simulation). Some of my work, such as Melman, my prompt-driven Playwright studio, is still private.

### Stack

```
Languages        Python · JavaScript · TypeScript · SQL · C
Application      Node.js · React · Next.js · Express · Prisma · SQLite · WebSockets
UI automation    Playwright · Selenium · Appium · Robot Framework
Mobile / devices ADB · scrcpy · WebDriverAgent · Appium · device labs
API              Postman · REST · data-driven collections · API checks before client work
Test management  Jira · Xray · TestRail · Zephyr · Testlink · Azure DevOps
Defects          Jira · Bugzilla · Azure DevOps
Platform         Linux · Git · OKD · CI/CD · GitHub Actions · Confluence · LambdaTest
Practice         Test strategy · architecture · E2E · API · functional · integration
                 regression · risk · defect management · Agile / Scrum · team leadership
Exploring        AI agents for testing · LLM-assisted case generation · k6 · JMeter
                 load and performance
```

### Education

- **M.Sc.** Computer Engineering — Artificial Intelligence, Islamic Azad University, Science and Research Branch. Thesis: identifying users across devices with a modified XGBoost method
- **B.Sc.** Computer Engineering — Hardware, Hamedan University of Technology. Thesis: sponsored search in social networks, game theory

### Contact

📧 **miladgmil@gmail.com** · 🌍 Tehran, Iran  
💼 [LinkedIn](https://www.linkedin.com/in/milad-ashrafi) · 🐙 [GitHub](https://github.com/Miladashrafii)
