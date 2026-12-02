<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:102637,100:237D83&amp;height=120&amp;section=header" width="100%" alt="Profile header">
  <h1>KILLO HEMA KOTI JANARDHAN PADAL</h1>
  <p><strong>Aspiring Forward Deployed Engineer</strong></p>
  <p>Mechanical Engineering · Data Analytics · Software Development</p>
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;size=19&amp;duration=2800&amp;pause=1600&amp;color=9AEEE2&amp;background=102637&amp;repeat=true&amp;center=true&amp;vCenter=true&amp;width=540&amp;height=52&amp;lines=Who+uses+this+every+day%3F;Where+does+the+work+slow+down%3F;How+will+we+know+it+helped%3F" alt="Who uses this every day? Where does the work slow down? How will we know it helped?">
  <p>
    <a href="https://github.com/hemakoti18"><img src="https://img.shields.io/badge/GitHub-hemakoti18-102637?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub profile"></a>
    <img src="https://img.shields.io/badge/Focus-Forward%20Deployed%20Engineering-237D83?style=flat-square" alt="Forward Deployed Engineering">
  </p>
</div>

## About me

I approach software development with a problem-solving mindset, focusing on building practical solutions that deliver real value. Before developing a feature, form, or dashboard, I aim to understand the user's needs, identify the problem, and determine how technology can simplify workflows and improve decision-making.

My goal is to bridge the gap between technical solutions and real-world business challenges by creating scalable, user-focused, and impactful applications.

**Understand the workflow → Build the solution → Test with users → Measure the impact**

[Featured projects](#featured-projects) · [Hands-on stack](#hands-on-stack) · [Selected work](#selected-work) · [Engineering roadmap](#engineering-roadmap)

## Featured projects

Projects focused on practical problems in healthcare and education.

### [Aarogya Drishti](https://github.com/hemakoti18/Arogyadrishti) · Digital healthcare and AI-assisted screening

A screening-to-care platform developed for AAROHAN 2026 to help healthcare teams coordinate oral health screening, clinical review, referrals and patient follow-up in one workspace.

- **Solution:** Multilingual patient workflows, oral-image quality checks, research-stage AI screening assistance, clinician review and follow-up tracking.
- **Intended impact:** Improve continuity of care, make pending referrals easier to track and support healthcare workers in areas with connectivity or language barriers.
- **Tech stack:** React, TypeScript, Vite, Node.js, Supabase, PostgreSQL, MobileNetV3, Playwright.
- **Status:** Hosted pilot; AI predictions remain under validation and require clinician review.

[![Source code](https://img.shields.io/badge/Source%20code-GitHub-102637?style=flat-square&logo=github)](https://github.com/hemakoti18/Arogyadrishti) [![Hosted pilot](https://img.shields.io/badge/Hosted%20pilot-Open%20app-237D83?style=flat-square&logo=render&logoColor=white)](https://aarogya-drishti-om9g.onrender.com/)

---

### [Smart YTC Attendance Portal](https://github.com/hemakoti18/YTC-Attendance-Portal) · Education and workflow automation

A browser-based student management application designed for instructors at Aarohan Institution, Pedabayalu, to simplify daily attendance and student performance tracking.

- **Solution:** Date- and session-based attendance, live statistics, student enrollment, attendance history, performance dashboards and CSV reporting.
- **Intended impact:** Reduce manual record-keeping, simplify attendance reporting and help instructors identify students who may need additional support.
- **Tech stack:** HTML5, CSS3, JavaScript, browser localStorage.
- **Status:** Browser-based implementation with local persistence; shared backend and server-side authentication are not yet implemented.

[![Source code](https://img.shields.io/badge/Source%20code-GitHub-102637?style=flat-square&logo=github)](https://github.com/hemakoti18/YTC-Attendance-Portal)

## Hands-on stack

![HTML, CSS, JavaScript, Python, MySQL, Git and GitHub](https://skillicons.dev/icons?i=html,css,js,py,mysql,git,github&perline=7)

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/pandas/pandas-original.svg" height="36" alt="pandas"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/numpy/numpy-original.svg" height="36" alt="NumPy"> <img src="https://api.iconify.design/vscode-icons/file-type-excel.svg" height="36" alt="Excel"> <img src="https://api.iconify.design/logos/microsoft-power-bi.svg" height="36" alt="Power BI">

| Area | Tools I use | What I use them for |
| --- | --- | --- |
| Web development | HTML, CSS, JavaScript | Build forms, handle clicks and update a dashboard as records change. |
| Data analysis | Python, pandas, NumPy, SQL (MySQL) | Clean records, join tables and compare groups. |
| Business intelligence | Excel, Power Query, Power BI, DAX | Shape data, define measures and build reports people can filter. |
| Version control | Git, GitHub | Work on feature branches, compare changes and keep a commit history. |

## Selected work

### AttendEase · Student attendance portal

Our team built a browser app for teachers taking roll call. A teacher can choose a date, search by name or roll number, correct a mark and export the day's register to CSV. Records stay in the browser's `localStorage` between visits.

One detail matters during roll call. A student can be **present**, **absent** or **unmarked**. If 8 are present, 2 absent and 5 unmarked, the dashboard shows **80% present among the 10 marked students**. The teacher can see which names still need a mark.

<!-- [View the project on GitHub](YOUR_PROJECT_URL) -->

### Food delivery profitability · Analytics practice

**Orders went up. Did each order earn more?** I compare profit per order with delivery cost per order in a monthly dataset. If profit per order falls while delivery cost per order rises, I'd ask for order-level data by route and basket size to see where margins changed.

## Engineering roadmap

Technologies and practices I plan to deepen, rather than a claim of proficiency in every tool listed.

![TypeScript, React, FastAPI, PostgreSQL, Linux, Bash, Docker, AWS, GitHub Actions, Terraform, Kubernetes and Grafana](https://skillicons.dev/icons?i=ts,react,fastapi,postgres,linux,bash,docker,aws,githubactions,terraform,kubernetes,grafana&perline=6)

My next milestone is to give AttendEase a shared **FastAPI** backend and **PostgreSQL** database. A teacher should be able to correct a mark on a laptop, refresh the roster on a second device and see the updated status. I'd then ask a teacher to try it during roll call and compare completion times with their current process.

<details>
<summary><strong>Explore the technologies I plan to learn for forward deployed engineering</strong></summary>

| Capability | Technologies to learn | What I want to do with them |
| --- | --- | --- |
| Frontend | TypeScript, React | Show whether a form is saving, saved or ready to retry. |
| APIs and integrations | FastAPI, REST, OpenAPI, webhooks, Amazon SQS | Import a roster from another system and handle duplicate updates. |
| Data engineering | PostgreSQL, dbt, Apache Airflow | Validate incoming records and build daily reporting tables. |
| Cloud and delivery | Linux, Bash, Docker, AWS, GitHub Actions | Run tests on a change and deploy the tested build. |
| Infrastructure | Terraform, Kubernetes | Recreate an environment from code and roll out a service update. |
| Identity and access | OpenID Connect, OAuth 2.0, role-based access control | Give teachers access to the classes they manage. |
| Testing and observability | pytest, Playwright, OpenTelemetry, Grafana | Test a complete roll call and trace a failed save. |
| Applied AI | LLM APIs, embeddings, pgvector, retrieval-augmented generation (RAG), evaluations | Check whether a document assistant answers from the right source. |

</details>

## Connect

I'm interested in early-career engineering roles where I can build software alongside the people using it, especially in manufacturing and education.

[GitHub profile](https://github.com/hemakoti18) · [Explore my repositories](https://github.com/hemakoti18?tab=repositories)

<!-- [Connect on LinkedIn](YOUR_LINKEDIN_URL) -->

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:102637,100:237D83&amp;height=85&amp;section=footer" width="100%" alt="Profile footer">
</div>
