<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Farouk Hasnaoui. Backend engineer: Node.js, Go, Python, AWS. Beside the name, rotating circles draw the letter pi.">
</picture>

I'm a backend engineer and **AWS Certified Solutions Architect** in Dublin, with the **right to work in Ireland**. I like finding out what a business really needs, then building it so it costs as little as possible to run.

Right now I'm at micro1, where I turn real code repositories into engineering problems that train and test frontier AI models.

**[Portfolio](https://www.faroukhasnaoui.tech)** · **[Download my CV](https://www.faroukhasnaoui.tech/cv/Farouk-Hasnaoui-Backend-Engineer-CV.pdf)** · **[LinkedIn](https://linkedin.com/in/faroukhasnaoui)** · **[YouTube](https://youtube.com/@farouk.hasnaoui)** · **[Email](mailto:contact@faroukhasnaoui.tech)**

## ApplyMind remembers which CV you sent where

<a href="https://applymind.faroukhasnaoui.tech"><img src="assets/applymind-dark.jpg" width="100%" alt="ApplyMind, showing a list of job applications with the CV sent to each one"></a>

When you apply to a lot of jobs, you forget which CV went where, and then a recruiter calls. ApplyMind saves every application automatically, and AI scores how well each job matches your profile. Several of my colleagues use it for free, because I designed it to run on pennies.

**[Try the demo](https://applymind.faroukhasnaoui.tech)** · **[Watch the video](https://streamable.com/91mrqc)** · Code: [backend](https://github.com/faroukhasnaoui/applymind-backend), [dashboard](https://github.com/faroukhasnaoui/applymind-dashboard), [extension](https://github.com/faroukhasnaoui/applymind-extension)

<sub>Go · AWS Lambda · PostgreSQL · AWS CDK · Next.js · browser extension</sub>

## More things I've built

| Project | Why, and what changed |
|---|---|
| **[AWS release pipeline](https://github.com/faroukhasnaoui/aws-portfolio-1-cicd-ops)**<br><sub>AWS CDK · ECS Fargate · CodePipeline</sub> | I used to manage releases by hand. Now new versions go live gradually, and a bad one is rolled back before most users see it. [Watch it happen](https://www.loom.com/share/ae7642c083e247b19e16a83688d6b1e2) |
| **[Job Match Notifier](https://github.com/faroukhasnaoui/freelance-job-notifier)**<br><sub>Go · MCP · Claude · Telegram · systemd</sub> | I often applied to freelance jobs hours after they were posted. Now the good matches reach my phone with a draft proposal, which I check and send myself. The AI is only allowed to search, so it can't message anyone or apply. |
| **[Dentalistasyon](https://dentalistasyon.com/en)**<br><sub>NestJS · AWS · Python</sub> | An online store for dental supplies, built to stay fast when many people are browsing. I also automated the clean-up of about 10,000 product photos, which saved the client about €400 and a lot of manual work. |
| **[Elegant Cutz](https://elegantcutz.ie)**<br><sub>Next.js · TypeScript</sub> | Customers of this barbershop can check prices and book a time without calling. The owner only pays for a small server, the domain and email. |
| **[Manim-Videos](https://github.com/faroukhasnaoui/Manim-Videos)**<br><sub>Python · Manim · Make</sub> | Editing was taking time away from the math. Now I record my voice, and one command renders and edits the video. |

## Open source

Seven pull requests merged into six projects:

| Project | What changed |
|---|---|
| **[Woxi](https://github.com/ad-si/Woxi/pull/4196)**<br><sub>Rust</sub> | **From over a minute to 18 ms.** It was checking every number one by one. I used number theory instead. |
| **[Numen](https://github.com/jiva-studio/numen/pull/5507)**<br><sub>Go</sub> | **Mutation score from 80% to 96%.** I tested the code that decides when old chats are deleted, including leap years, month ends and clock changes. |
| **[go-gin-clean-starter](https://github.com/Caknoooo/go-gin-clean-starter/pull/84)**<br><sub>Go</sub> | **Safer logins.** I added short-lived access tokens with refresh tokens, plus [stricter validation and error handling](https://github.com/Caknoooo/go-gin-clean-starter/pull/83). |
| **[react-icon-cloud](https://github.com/teaguestockwell/react-icon-cloud/pull/17)**<br><sub>TypeScript</sub> | **Icons that all came out black.** I hit the bug on a client's website, traced it and fixed it for everyone. |
| **[mathua](https://github.com/mathua-com/mathua/pull/486)**<br><sub>Go</sub> | **A theorem, stated correctly.** One question didn't state Legendre's three-square theorem precisely. |
| **[pyBEMT](https://github.com/kegiljarhus/pyBEMT/pull/3)**<br><sub>Python</sub> | **Propellers in 3D airflow.** I was using it for my research and it ignored 3D airflow, so I added a correction. |

## LeetCode, the weird way

On [YouTube](https://youtube.com/@farouk.hasnaoui), I solve coding problems with math you wouldn't expect. The [code is here](https://github.com/faroukhasnaoui/leetcode-the-weird-way), next to the usual answers.

| [![Two Sum, solved with polynomials](assets/video-sum.jpg)](https://youtu.be/hB8TNHhyqFQ) | [![The sliding window is secretly a staircase](assets/video-stairs.jpg)](https://youtu.be/U9tvkhYR8Gs) | [![The answer is never more than 4](assets/video-squares.jpg)](https://youtu.be/jfqADgxKNKo) |
|:---:|:---:|:---:|
| Two Sum, solved with polynomials | The sliding window is secretly a staircase | The answer is never more than 4 |

## Before software

I have a master's degree in mechanical engineering, taught math and physics, and wrote two research papers as first author:

- **[Predicting thrust and power in drone propellers with a neural network](https://www.researchgate.net/publication/413872834_A_Neural_Network-Based_Approach_for_Predicting_Thrust_and_Power_Coefficients_in_Drone_Propeller_Performances).** Accepted at AIAA SciTech 2024, then withdrawn because a visa delay kept me from attending.
- **[Aerodynamic analysis of a small-scale drone propeller](https://www.researchgate.net/publication/378825910_Aerodynamic_analysis_of_a_small-scale_drone_propeller_using_the_blade_element_momentum_method).** Published in the Algerian Journal of Engineering and Technology, 2023.

## What I work with

- **Languages:** TypeScript, JavaScript, Go, Python, SQL
- **Backend:** Node.js, NestJS, Express, FastAPI, Go (chi), REST APIs, OAuth, JWT
- **Cloud and DevOps:** AWS ([certified](https://www.credly.com/badges/c4c18dfd-2f6a-4b55-87f2-cddd9d5c11ef)), CDK, Docker, GitHub Actions, Nginx, Linux
- **Data:** PostgreSQL, MongoDB
- **Frontend:** React, Next.js

## Hiring a backend or cloud engineer?

I'm looking for a team in Ireland, on-site or hybrid, and I'm open to remote worldwide. Write to me at **[contact@faroukhasnaoui.tech](mailto:contact@faroukhasnaoui.tech)**.

Need something built or fixed instead? [See my freelance work](https://www.faroukhasnaoui.tech/freelance).
