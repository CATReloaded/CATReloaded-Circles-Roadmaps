<h1 align="center"> DevOps Roadmap</h1>

<p align="center">
A complete roadmap to become a DevOps Engineer from beginner to advanced.
</p>
<p align="center">
  <img src="assets/devops-banner.jpeg" alt="DevOps Roadmap Banner" width="900"/>
</p>

<p align="center">


</p>

---
## DevOps Roadmap 

> This roadmap is maintained by [Mohamed Ahmed Khalil](https://github.com/mohammd-khalil).

## 1. Introduction

DevOps is not a set of tools. It is a way of working: developers and operations people collaborating, automating repetitive work, and getting fast feedback from every change. This roadmap takes a beginner with little or no prior Linux or DevOps knowledge and teaches them to explain and build a basic automated delivery workflow:

**source control → container image → CI pipeline → cloud infrastructure → Kubernetes deployment → GitOps → monitoring.**

- **Audience:** Beginners (assume little or no prior Linux/DevOps knowledge)
- **Duration:** 35 weeks
- **Focus:** This is a **DevOps-first** curriculum, not an AWS administration course. Cloud is introduced as an environment on which to practise delivery and operations. The focus stays on collaboration, automation, repeatability, deployment, reliability, security and feedback.

## 2. Levels

The roadmap is divided into 4 main levels, each level is divided into weeks and each week has a set of tasks to be completed.

1. [**Entry**](#entry): Good introduction to the field.
2. [**Beginner**](#beginner): Linux, networking, Git and scripting foundations.
3. [**Intermediate**](#intermediate): Containers, CI/CD, cloud and Infrastructure as Code.
4. [**Advanced**](#advanced): Kubernetes, packaging, GitOps, observability and end-to-end project


<a id="entry"></a>
## 2.1. Entry Level ( Week 1 )
It includes the following topics:

- What is DevOps?
In this stage, you understand what DevOps is, why automation, collaboration and feedback matter, and the high-level flow from code commit to production and monitoring.

<a id="beginner"></a>
## 2.2. Beginner Level

It includes the following topics:

- Linux Foundations
- Networking Foundations
- Git, GitHub and Scripting

| 📅 Phase | 📚 Topics | 📖 Resources | ✅ Tasks |
| --- | --- | --- | --- |
| Week 2 |  Linux, terminal and filesystem |  • Recommended: [Learn Linux in 3 hours — Dolfined](https://www.youtube.com/watch?v=nmAVyCWp_dg) — **i̲n̲t̲r̲o̲**: 0:00 - 29:39; **t̲e̲r̲m̲i̲n̲a̲l̲ ̲&̲ ̲c̲o̲m̲m̲a̲n̲d̲s̲**: 42:49 - 1:12:13; **f̲i̲l̲e̲s̲y̲s̲t̲e̲m̲**: 1:12:13 - 1:42:55; **h̲e̲l̲p̲,̲ ̲m̲a̲n̲ ̲&̲ ̲V̲i̲m̲**: 1:42:55 - 2:16:42; **A̲W̲S̲ ̲l̲a̲b̲ ̲s̲e̲t̲u̲p̲ ̲(̲s̲k̲i̲p̲)̲**: 29:39 - 42:49<br>• Optional: [Linux Server Course — freeCodeCamp](https://www.youtube.com/watch?v=WMy3OzvBWc0) — **f̲i̲l̲e̲s̲ ̲c̲h̲a̲p̲t̲e̲r̲**: 3:02:32 - 3:51:20; covers the same material as Dolfined, watch only for a second explanation. | ➙ Install Ubuntu (WSL2, a virtual machine or an existing Linux environment). Create a directory structure for a fictional web application with at least 8 files across multiple folders. Copy, move, rename and inspect files using terminal commands only.<br>➙ Save the commands used in `commands.txt` and explain 10 of them. |
| Week 3 |  Users, permissions and processes |  • Recommended: [Learn Linux in 3 hours — Dolfined](https://www.youtube.com/watch?v=nmAVyCWp_dg) — **u̲s̲e̲r̲s̲,̲ ̲g̲r̲o̲u̲p̲s̲,̲ ̲p̲a̲s̲s̲w̲o̲r̲d̲s̲,̲ ̲s̲u̲d̲o̲,̲ ̲p̲e̲r̲m̲i̲s̲s̲i̲o̲n̲s̲**: 2:16:42 - 2:57:24<br>• Processes (ps, top, kill, jobs) — will be explained live. | ➙ Create two local users and a shared group (where permissions allow). Set permissions so group members can collaborate but other users cannot read the files. Run a long-lived process, identify it and stop it safely.<br>➙ Explain why using `sudo` for every command is a bad habit. |
| Week 4 |  Packages, services and logs |  • [Linux Server Course — freeCodeCamp](https://www.youtube.com/watch?v=WMy3OzvBWc0) — **i̲n̲s̲t̲a̲l̲l̲/̲u̲p̲d̲a̲t̲e̲ ̲s̲o̲f̲t̲w̲a̲r̲e̲**: 2:12:18 - 2:32:40; **s̲e̲r̲v̲i̲c̲e̲s̲,̲ ̲s̲y̲s̲t̲e̲m̲d̲,̲ ̲l̲o̲g̲s̲**: 3:51:20 - 4:16:40 | ➙ Install Nginx on Ubuntu. Check its service status. Start, stop and restart it. Replace the default page with a simple custom HTML page. Inspect the service logs.<br>➙ Write a short troubleshooting note: how would you investigate if the page did not load? |
| Week 5 |  Linux administration checkpoint |  • Recommended: [Learn Linux in 3 hours — Dolfined](https://www.youtube.com/watch?v=nmAVyCWp_dg) — **i̲n̲p̲u̲t̲/̲o̲u̲t̲p̲u̲t̲ ̲r̲e̲d̲i̲r̲e̲c̲t̲i̲o̲n̲,̲ ̲p̲i̲p̲e̲l̲i̲n̲i̲n̲g̲**: 2:57:24 - 3:21:26<br>• Recommended: [Linux Server Course — freeCodeCamp](https://www.youtube.com/watch?v=WMy3OzvBWc0) — **s̲t̲o̲r̲a̲g̲e̲ ̲(̲d̲i̲s̲k̲ ̲u̲s̲a̲g̲e̲ ̲f̲o̲r̲ ̲t̲h̲e̲ ̲r̲u̲n̲b̲o̲o̲k̲)̲**: 1:17:13 - 2:12:18<br>• Optional: freeCodeCamp — **k̲e̲r̲n̲e̲l̲/̲b̲o̲o̲t̲ ̲(̲r̲e̲v̲i̲s̲i̲o̲n̲)̲**: 0:34 - 37:20; **s̲e̲r̲v̲e̲r̲ ̲r̲o̲l̲e̲s̲ ̲(̲r̲e̲v̲i̲s̲i̲o̲n̲)̲**: 4:16:40 - 4:49:50 | ➙ Mini Linux server runbook: a script that checks disk usage and memory (`df -h`, `free -h`), a script or documented commands that check whether Nginx is active, a log-search example using `grep`, and a backup archive of the custom website directory.<br>➙ Write a `RUNBOOK.md` explaining how to start, stop, inspect and troubleshoot the service.|
| Week 6 |  Networking basics and IP addressing |  • [Network Fundamentals — Eng. Mohamed Tanany (playlist)](https://www.youtube.com/playlist?list=PLLlr6jKKdyK1gZVw0uSObEHCrIWRHr9Z6) — **n̲e̲t̲w̲o̲r̲k̲ ̲b̲a̲s̲i̲c̲s̲**: Videos 1 - 6; **I̲P̲ ̲a̲d̲d̲r̲e̲s̲s̲i̲n̲g̲**: Videos 14 - 15; **s̲u̲b̲n̲e̲t̲t̲i̲n̲g̲ ̲p̲a̲r̲t̲ ̲1̲**: Video 16 | ➙ Run `ip addr` and `ip route` (or platform equivalents). Identify the local IP, interface and default gateway. Classify the IP as private or public.<br>➙ Draw a simple diagram of the device, router and internet, and explain what a subnet mask tells you. |
| Week 7 |  DNS, ports and common protocols |  • [Network Fundamentals — Eng. Mohamed Tanany (playlist)](https://www.youtube.com/playlist?list=PLLlr6jKKdyK1gZVw0uSObEHCrIWRHr9Z6) — **O̲S̲I̲ ̲m̲o̲d̲e̲l̲**: Videos 7 - 9; **p̲r̲o̲t̲o̲c̲o̲l̲s̲ ̲&̲ ̲p̲o̲r̲t̲s̲**: Videos 10 - 11; **D̲H̲C̲P̲**: Video 12; **d̲a̲t̲a̲ ̲u̲n̲i̲t̲ ̲p̲e̲r̲ ̲l̲a̲y̲e̲r̲**: Video 13<br>• DNS — will be explained live. | ➙ Use `nslookup` or `dig` to resolve 3 domains. Use `curl -I` to inspect response headers for a website. Identify the destination port for HTTP and HTTPS. Use `ss -tuln` to inspect listening ports on your machine.<br>➙ Draw the DNS → IP → TCP connection → HTTP request flow. |
| Week 8 |  Routing, firewalls and troubleshooting |  • [Network Fundamentals — Eng. Mohamed Tanany (playlist)](https://www.youtube.com/playlist?list=PLLlr6jKKdyK1gZVw0uSObEHCrIWRHr9Z6) — **s̲u̲b̲n̲e̲t̲t̲i̲n̲g̲ ̲p̲a̲r̲t̲s̲ ̲2̲–̲4̲**: Videos 17 - 19; **I̲P̲v̲6̲ ̲p̲a̲r̲t̲s̲ ̲1̲–̲4̲**: Videos 23 - 26; **s̲u̲b̲n̲e̲t̲t̲i̲n̲g̲ ̲p̲a̲r̲t̲s̲ ̲5̲–̲7̲ ̲(̲o̲p̲t̲i̲o̲n̲a̲l̲)̲**: Videos 20 - 22<br>• Routing and firewalls — will be explained live. | ➙ Create a local Nginx service. Test it locally with `curl`. Inspect its listening port. Stop the service and observe the difference.<br>➙ Create a decision tree for "website is unreachable". Do not expose a test service to the public internet for this task.|
| Week 9 |  Git fundamentals |  • [Git & GitHub — Code with Ramy](https://www.youtube.com/watch?v=BOjHTIQTt80) — **i̲n̲t̲r̲o̲,̲ ̲f̲i̲r̲s̲t̲ ̲c̲o̲m̲m̲i̲t̲,̲ ̲p̲u̲s̲h̲,̲ ̲l̲o̲g̲**: 0:00 - 35:49 (approx.); **.̲g̲i̲t̲i̲g̲n̲o̲r̲e̲**: 1:13:33 - 1:15:00 | ➙ Create a GitHub repository. Add the Week 5 runbook and scripts. Make at least 5 meaningful commits. Add a `.gitignore`. Edit the README to include setup and usage instructions.<br>➙ Confirm that no secrets or private keys are committed. |
| Week 10 |  Branches and team collaboration |  • [Git & GitHub — Code with Ramy](https://www.youtube.com/watch?v=BOjHTIQTt80) — **b̲r̲a̲n̲c̲h̲i̲n̲g̲**: 35:49 - 2:27:57 (approx.); **m̲e̲r̲g̲e̲**: 1:33:52; **p̲u̲l̲l̲ ̲r̲e̲q̲u̲e̲s̲t̲**: ~1:50; **m̲e̲r̲g̲e̲ ̲c̲o̲n̲f̲l̲i̲c̲t̲**: 2:02:11; **c̲l̲o̲n̲e̲**: 2:19:04; **f̲o̲r̲k̲**: 2:25:30 | ➙ Create a feature branch. Make a change to the README or runbook. Open a Pull Request. Ask another member to review it. Resolve one intentionally created merge conflict. Merge the PR after review.<br>➙ PR link, reviewer feedback and a short conflict-resolution note. |
| Week 11 |  Bash scripting and task automation |  • Recommended: **s̲c̲r̲i̲p̲t̲i̲n̲g̲ ̲c̲o̲n̲s̲t̲r̲u̲c̲t̲s̲ ̲(̲v̲a̲r̲i̲a̲b̲l̲e̲s̲,̲ ̲c̲o̲n̲d̲i̲t̲i̲o̲n̲s̲,̲ ̲l̲o̲o̲p̲s̲)̲**: [Bash Scripting Tutorial — w3schools](https://www.w3schools.com/bash/bash_script.php)<br>• Recommended: [Learn Linux in 3 hours — Dolfined](https://www.youtube.com/watch?v=nmAVyCWp_dg) — **s̲h̲e̲l̲l̲ ̲b̲a̲s̲i̲c̲s̲**: 51:30 - 58:49<br>• Recommended: [Linux Server Course — freeCodeCamp](https://www.youtube.com/watch?v=WMy3OzvBWc0) — **c̲r̲o̲n̲/̲s̲c̲h̲e̲d̲u̲l̲i̲n̲g̲**: 4:49:50 - 5:06:30 | ➙ Write a Bash script that prints date/time and hostname, reports disk and memory usage, checks whether Nginx is active, prints a clear PASS/FAIL status, and exits with a non-zero code if a required check fails. Include usage instructions in the README.|

In this stage, you can operate and troubleshoot a Linux machine, understand how applications and servers communicate, collaborate with Git, and automate basic operations with Bash.

<a id="intermediate"></a>
## 2.3. Intermediate Level

It includes the following topics:

- Containers with Docker
- CI/CD with GitHub Actions
- Cloud Foundations with AWS
- Infrastructure as Code and Configuration Management

| 📅 Phase | 📚 Topics | 📖 Resources | ✅ Tasks |
| --- | --- | --- | --- |
| Week 12 |  Why containers? Docker fundamentals |  • Recommended: [Docker — Codographia (playlist)](https://www.youtube.com/watch?v=DFyPl2cZM2g&list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ&index=2) — **c̲o̲n̲c̲e̲p̲t̲s̲,̲ ̲a̲r̲c̲h̲i̲t̲e̲c̲t̲u̲r̲e̲,̲ ̲i̲n̲s̲t̲a̲l̲l̲a̲t̲i̲o̲n̲,̲ ̲s̲e̲t̲t̲i̲n̲g̲s̲,̲ ̲b̲a̲s̲i̲c̲ ̲c̲o̲m̲m̲a̲n̲d̲s̲,̲ ̲B̲a̲s̲h̲ ̲n̲a̲v̲i̲g̲a̲t̲i̲o̲n̲**: Videos 1 - 8<br>• Optional: [Docker for beginners — DolfinED (Arabic, 2:20:05)](https://youtu.be/3suEXkZI6Dc) — **i̲n̲t̲r̲o̲,̲ ̲i̲n̲s̲t̲a̲l̲l̲,̲ ̲f̲i̲r̲s̲t̲ ̲c̲o̲n̲t̲a̲i̲n̲e̲r̲,̲ ̲p̲o̲r̲t̲s̲**: 0:00 - ~20:00 (approx.) | ➙ Install Docker using the official installation path for your OS. Run an Nginx container. Map a host port to container port 80. Inspect logs and container status. Stop and remove the container.<br>➙ Document every command and explain image vs container. |
| Week 13 |  Dockerfiles and building images |  • Recommended: [Docker — Codographia (playlist)](https://www.youtube.com/watch?v=DFyPl2cZM2g&list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ&index=2) — **t̲a̲g̲s̲/̲l̲a̲y̲e̲r̲s̲/̲D̲o̲c̲k̲e̲r̲f̲i̲l̲e̲s̲,̲ ̲p̲u̲s̲h̲ ̲t̲o̲ ̲H̲u̲b̲,̲ ̲b̲u̲i̲l̲d̲i̲n̲g̲ ̲f̲r̲o̲m̲ ̲D̲o̲c̲k̲e̲r̲f̲i̲l̲e̲,̲ ̲D̲o̲c̲k̲e̲r̲i̲z̲e̲ ̲a̲p̲p̲s̲**: Videos 9 - 13; **E̲N̲T̲R̲Y̲P̲O̲I̲N̲T̲ ̲v̲s̲ ̲C̲M̲D̲**: Video 32<br>• Optional: [Docker for beginners — DolfinED (Arabic, 2:20:05)](https://youtu.be/3suEXkZI6Dc) — **i̲m̲a̲g̲e̲s̲,̲ ̲D̲o̲c̲k̲e̲r̲f̲i̲l̲e̲,̲ ̲b̲u̲i̲l̲d̲,̲ ̲p̲u̲s̲h̲**: ~20:00 - 1:59:19 (approx.) | ➙ Create a small HTML/CSS website. Write a Dockerfile based on Nginx. Copy the website into the correct web root. Build a versioned image. Run it with a port mapping.<br>➙ Add `.dockerignore` and document how to rebuild. |
| Week 14 |  Volumes, networks and environment variables |  • Recommended: [Docker — Codographia (playlist)](https://www.youtube.com/watch?v=DFyPl2cZM2g&list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ&index=2) — **d̲a̲t̲a̲ ̲m̲a̲n̲a̲g̲e̲m̲e̲n̲t̲,̲ ̲v̲o̲l̲u̲m̲e̲s̲,̲ ̲b̲i̲n̲d̲ ̲m̲o̲u̲n̲t̲s̲,̲ ̲n̲e̲t̲w̲o̲r̲k̲i̲n̲g̲,̲ ̲b̲r̲i̲d̲g̲e̲ ̲n̲e̲t̲w̲o̲r̲k̲**: Videos 16 - 20<br>• Optional: [Docker for beginners — DolfinED (Arabic, 2:20:05)](https://youtu.be/3suEXkZI6Dc) — **n̲e̲t̲w̲o̲r̲k̲i̲n̲g̲,̲ ̲v̲o̲l̲u̲m̲e̲s̲**: 1:59:19 - 2:20:05 | ➙ Run a database container using a named volume. Restart or recreate the container and verify that data persists. Create a user-defined Docker network. Connect a second container to the network.<br>➙ Document which data is persistent and where configuration is supplied. Use dummy credentials only; do not commit real secrets. |
| Week 15 |  Docker Compose and multi-container applications |  • [Docker — Codographia (playlist)](https://www.youtube.com/watch?v=DFyPl2cZM2g&list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ&index=2) — **C̲o̲m̲p̲o̲s̲e̲ ̲i̲n̲t̲r̲o̲,̲ ̲C̲o̲m̲p̲o̲s̲e̲ ̲w̲i̲t̲h̲ ̲W̲o̲r̲d̲P̲r̲e̲s̲s̲ ̲&̲ ̲M̲y̲S̲Q̲L̲,̲ ̲N̲o̲d̲e̲.̲j̲s̲ ̲w̲i̲t̲h̲ ̲C̲o̲m̲p̲o̲s̲e̲**: Videos 23 - 25; **D̲o̲c̲k̲e̲r̲ ̲v̲s̲ ̲C̲o̲m̲p̲o̲s̲e̲ ̲v̲s̲ ̲S̲w̲a̲r̲m̲ ̲v̲s̲ ̲K̲u̲b̲e̲r̲n̲e̲t̲e̲s̲ ̲(̲o̲p̲t̲i̲o̲n̲a̲l̲)̲**: Video 27<br>• Note: the DolfinED video has no Compose section; Compose comes from Codographia only. | ➙ Create a Compose project with a web service and a database. Configure a dedicated network and persistent database volume. Use an `.env.example` file for sample configuration.<br>➙ Add a README with startup, shutdown and troubleshooting commands. Ensure `.env` containing local credentials is ignored by Git.|
| Week 16 |  CI concepts and first GitHub Actions workflow |  • [GitHub Actions Tutorial — TechWorld with Nana](https://youtu.be/R8_veQiYBjI) — **w̲h̲a̲t̲ ̲G̲i̲t̲H̲u̲b̲ ̲A̲c̲t̲i̲o̲n̲s̲ ̲i̲s̲,̲ ̲b̲a̲s̲i̲c̲ ̲c̲o̲n̲c̲e̲p̲t̲s̲,̲ ̲d̲e̲m̲o̲:̲ ̲c̲r̲e̲a̲t̲e̲ ̲a̲ ̲C̲I̲ ̲w̲o̲r̲k̲f̲l̲o̲w̲**: 0:00 - 13:04 | ➙ Add a workflow under `.github/workflows/`. Trigger it on push and Pull Request. Include a simple validation step (for example, check that required files exist). Make a change and capture a successful run.<br>➙ Add a README section explaining when the workflow runs. |
| Week 17 |  Build and test automation |  • [GitHub Actions Tutorial — TechWorld with Nana](https://youtu.be/R8_veQiYBjI) — **w̲o̲r̲k̲f̲l̲o̲w̲ ̲f̲i̲l̲e̲ ̲s̲y̲n̲t̲a̲x̲,̲ ̲r̲u̲n̲n̲e̲r̲s̲**: 13:04 - 24:35<br>• Secrets and artifacts — will be explained live. | ➙ Extend the Week 16 workflow. Add one automated check appropriate to the chosen app (unit test, lint, or static validation). Make the workflow fail intentionally, inspect the logs, then fix it. Upload a build artifact if the project produces one.<br>➙ Explain what blocks a Pull Request from passing. |
| Week 18 |  Build and publish Docker images |  • [GitHub Actions Tutorial — TechWorld with Nana](https://youtu.be/R8_veQiYBjI) — **b̲u̲i̲l̲d̲ ̲D̲o̲c̲k̲e̲r̲ ̲i̲m̲a̲g̲e̲,̲ ̲p̲u̲s̲h̲ ̲t̲o̲ ̲r̲e̲g̲i̲s̲t̲r̲y̲**: 24:35 - end<br>• Docker resources (Weeks 13–15) for revision. | ➙ Extend the project from Weeks 13–15. On a push to the main branch, build a Docker image. Tag it with the commit SHA. Publish it to a registry such as GitHub Container Registry (GHCR). Store credentials only in GitHub Secrets or use an appropriate short-lived identity mechanism.<br>➙ Add instructions for pulling and running the published image.|
| Week 19 |  Cloud concepts and AWS global infrastructure |  • [AWS Cloud Practitioner CLF-C02 — Arabic (playlist)](https://www.youtube.com/playlist?list=PLZmPGUyBFvUqo76bXGnXq9EofsaV2d8K5) — **i̲n̲t̲r̲o̲**: Video 1; **C̲l̲o̲u̲d̲F̲r̲o̲n̲t̲,̲ ̲R̲o̲u̲t̲e̲5̲3̲,̲ ̲g̲l̲o̲b̲a̲l̲ ̲i̲n̲f̲r̲a̲s̲t̲r̲u̲c̲t̲u̲r̲e̲**: Video 17; **b̲i̲l̲l̲i̲n̲g̲ ̲&̲ ̲c̲o̲s̲t̲s̲,̲ ̲o̲r̲g̲a̲n̲i̲z̲a̲t̲i̲o̲n̲**: Video 18; **s̲e̲c̲u̲r̲i̲t̲y̲ ̲(̲o̲p̲t̲i̲o̲n̲a̲l̲)̲**: Video 16 |  Create a one-page map grouping AWS services into compute, storage, networking, database, identity, monitoring and deployment.<br>➙ Explain regions vs Availability Zones. Write 5 cloud cost and security precautions. Do not create paid resources for this task. |
| Week 20 |  AWS IAM, EC2 and basic networking |  • [AWS Cloud Practitioner CLF-C02 — Arabic (playlist)](https://www.youtube.com/playlist?list=PLZmPGUyBFvUqo76bXGnXq9EofsaV2d8K5) — **E̲C̲2̲**: Video 2; **E̲C̲2̲ ̲L̲A̲B̲**: Video 3; **I̲A̲M̲**: Video 6; **V̲P̲C̲ ̲N̲e̲t̲w̲o̲r̲k̲i̲n̲g̲**: Video 9; **V̲P̲C̲ ̲l̲a̲b̲**: Video 10<br>• Revision: Linux and networking resources from Weeks 2–8. | ➙ Safe EC2 lab (only if an approved account is available): launch a small eligible instance only after checking current pricing and account limits. Apply a restrictive security group; do not open SSH to the whole internet if avoidable. Connect using SSH and inspect the server. Install Nginx and verify the service. Terminate the instance and remove associated resources when finished.<br>➙ If no safe AWS account is available, complete the same server setup locally in a VM and submit an AWS architecture diagram instead. |
| Week 21 |  AWS storage, monitoring and operational basics |  • [AWS Cloud Practitioner CLF-C02 — Arabic (playlist)](https://www.youtube.com/playlist?list=PLZmPGUyBFvUqo76bXGnXq9EofsaV2d8K5) — **E̲C̲2̲ ̲s̲t̲o̲r̲a̲g̲e̲**: Video 4; **S̲3̲**: Video 5; **d̲a̲t̲a̲b̲a̲s̲e̲s̲ ̲&̲ ̲a̲n̲a̲l̲y̲t̲i̲c̲s̲**: Video 7; **S̲Q̲S̲,̲ ̲S̲N̲S̲,̲ ̲C̲l̲o̲u̲d̲W̲a̲t̲c̲h̲,̲ ̲C̲l̲o̲u̲d̲T̲r̲a̲i̲l̲,̲ ̲E̲v̲e̲n̲t̲B̲r̲i̲d̲g̲e̲,̲ ̲C̲o̲n̲f̲i̲g̲**: Video 12 | ➙ Draw a basic architecture for a static website or small web app. Identify where compute, storage, network security and monitoring would fit.<br>➙ Explain what should be public and what should remain private. Add a rough cost-risk checklist; do not invent exact pricing. Optional: a small S3 lab only in the approved account, cleaned up afterwards.|
| Week 22 |  Terraform fundamentals |  • [Terraform — Arabic](https://www.youtube.com/watch?v=Op5jZTQaUgo) — **I̲a̲C̲ ̲c̲o̲n̲c̲e̲p̲t̲s̲,̲ ̲T̲e̲r̲r̲a̲f̲o̲r̲m̲ ̲w̲o̲r̲k̲f̲l̲o̲w̲,̲ ̲s̲t̲a̲t̲e̲,̲ ̲c̲o̲n̲f̲i̲g̲u̲r̲a̲t̲i̲o̲n̲**: 0:00 - 36:15; **v̲a̲r̲i̲a̲b̲l̲e̲s̲**: 1:23:37 - 1:30:17 | ➙ Install Terraform. Use a local provider or a safe practice provider approved by the instructor. Define at least one resource. Add variables and outputs. Run `fmt`, `validate` and `plan`. Apply only if the resource is safe and local/approved; then destroy it.<br>➙ Explain the role of state. Do not commit state files containing sensitive data; use `.gitignore`. |
| Week 23 |  Terraform on AWS |  • [Terraform — Arabic](https://www.youtube.com/watch?v=Op5jZTQaUgo) — **h̲a̲n̲d̲s̲-̲o̲n̲ ̲l̲a̲b̲ ̲(̲a̲p̲p̲r̲o̲v̲e̲d̲ ̲A̲W̲S̲ ̲s̲a̲n̲d̲b̲o̲x̲ ̲o̲n̲l̲y̲)̲**: 36:15 - 1:23:37<br>• [AWS Cloud Practitioner CLF-C02 — Arabic (playlist)](https://www.youtube.com/playlist?list=PLZmPGUyBFvUqo76bXGnXq9EofsaV2d8K5) — **r̲e̲v̲i̲s̲i̲o̲n̲**: Videos 2 - 3 and 6 | ➙ Use only the instructor-approved AWS sandbox/account. Configure credentials using an approved profile or role; never place keys in `.tf` files. Create one small, low-cost resource selected by the instructor. Run `terraform plan` and explain the proposed changes before applying. Destroy the resource after evidence is collected.<br>➙ If no account is available, write the configuration and submit a plan using a safe mock/local workflow. |
| Week 24 |  Terraform structure, modules and collaboration |  • [Terraform — Arabic](https://www.youtube.com/watch?v=Op5jZTQaUgo) — **m̲o̲d̲u̲l̲e̲s̲**: 1:30:17 - end; **v̲a̲r̲i̲a̲b̲l̲e̲s̲ ̲(̲r̲e̲v̲i̲s̲i̲o̲n̲)̲**: 1:23:37 - 1:30:17<br>• Module authoring in depth — will be explained live. | ➙ Split the previous Terraform project into logical files. Create one small reusable module. Add a README explaining inputs and outputs. Add `.gitignore` for state, local overrides and sensitive files.<br>➙ Open a Pull Request for review.|
| Week 25 |  Ansible fundamentals |  • [Ansible — Arabic](https://www.youtube.com/watch?v=OTV31UiSmy4) — **w̲h̲a̲t̲ ̲A̲n̲s̲i̲b̲l̲e̲ ̲i̲s̲,̲ ̲i̲n̲s̲t̲a̲l̲l̲,̲ ̲p̲a̲s̲s̲w̲o̲r̲d̲l̲e̲s̲s̲ ̲S̲S̲H̲,̲ ̲m̲o̲d̲u̲l̲e̲s̲,̲ ̲i̲n̲v̲e̲n̲t̲o̲r̲y̲,̲ ̲Y̲A̲M̲L̲,̲ ̲p̲l̲a̲y̲b̲o̲o̲k̲**: 0:00 - 1:03:20 | ➙ Create an inventory for a local VM or approved lab server. Write a playbook that installs Nginx and ensures the service is running. Run it twice and compare the results. Add a task that copies a custom HTML page.<br>➙ Document how to run the playbook. |
| Week 26 |  Ansible roles and end-to-end server setup |  • [Ansible — Arabic](https://www.youtube.com/watch?v=OTV31UiSmy4) — **r̲o̲l̲e̲s̲,̲ ̲G̲a̲l̲a̲x̲y̲,̲ ̲p̲r̲o̲v̲i̲s̲i̲o̲n̲i̲n̲g̲,̲ ̲v̲a̲r̲i̲a̲b̲l̲e̲s̲/̲l̲o̲o̲p̲s̲/̲c̲o̲n̲d̲i̲t̲i̲o̲n̲s̲**: 1:03:20 - 1:38:48; **V̲a̲u̲l̲t̲ ̲(̲o̲p̲t̲i̲o̲n̲a̲l̲)̲**: 1:40:52 - end<br>• Handlers — will be explained live. | ➙ Refactor the Week 25 playbook into an Ansible role. Use a variable for the website title or package choice. Use a handler to restart/reload Nginx only when configuration changes. Add a verification step.<br>➙ Document how the role could be used after a Terraform-created server becomes available.|

In this stage, you can package and run a multi-container application, build and test automatically on every change, safely use basic AWS infrastructure, provision infrastructure and configure machines reproducibly.

<a id="advanced"></a>
## 2.4. Advanced Level

It includes the following topics:

- Kubernetes Foundations
- Kubernetes Packaging and GitOps
- Observability and Graduation

| 📅 Phase | 📚 Topics | 📖 Resources | ✅ Tasks |
| --- | --- | --- | --- |
| Week 27 |  Kubernetes architecture and first deployment |  • [Kubernetes fundamentals — Codographia (playlist)](https://www.youtube.com/watch?v=jTggu1HiKyY&list=PLX1bW_GeBRhDCHijCrMO5F-oHg52rRBpl) — **a̲r̲c̲h̲i̲t̲e̲c̲t̲u̲r̲e̲,̲ ̲M̲i̲n̲i̲k̲u̲b̲e̲,̲ ̲k̲u̲b̲e̲c̲t̲l̲,̲ ̲P̲o̲d̲s̲,̲ ̲l̲a̲b̲e̲l̲s̲/̲s̲e̲l̲e̲c̲t̲o̲r̲s̲,̲ ̲D̲e̲p̲l̲o̲y̲m̲e̲n̲t̲s̲,̲ ̲Y̲A̲M̲L̲ ̲m̲a̲n̲i̲f̲e̲s̲t̲s̲**: Videos 1 - 13; **M̲i̲n̲i̲k̲u̲b̲e̲ ̲i̲n̲s̲t̲a̲l̲l̲**: watch one of Videos 6 - 7 | ➙ Set up Minikube or Kind. Deploy a simple container image using a YAML manifest. Inspect Pods and Deployments. View logs and describe the Pod. Delete and recreate the deployment.<br>➙ Document the difference between a Pod and a Deployment. |
| Week 28 |  Services, configuration and storage |  • [Kubernetes fundamentals — Codographia (playlist)](https://www.youtube.com/watch?v=jTggu1HiKyY&list=PLX1bW_GeBRhDCHijCrMO5F-oHg52rRBpl) — **S̲e̲r̲v̲i̲c̲e̲s̲**: Videos 14 - 16; **s̲t̲o̲r̲a̲g̲e̲,̲ ̲p̲e̲r̲s̲i̲s̲t̲e̲n̲t̲ ̲v̲o̲l̲u̲m̲e̲s̲/̲c̲l̲a̲i̲m̲s̲**: Videos 29, 31 - 34; **C̲o̲n̲f̲i̲g̲M̲a̲p̲s̲,̲ ̲S̲e̲c̲r̲e̲t̲s̲**: Videos 35 - 39 | ➙ Deploy an app and expose it using a Service. Move non-sensitive configuration into a ConfigMap. Create a Secret using dummy values only. Verify that the application receives the expected configuration.<br>➙ Document how to inspect endpoints and logs. Do not commit real secrets or cluster credentials. |
| Week 29 |  Application operations and troubleshooting |  • [Kubernetes fundamentals — Codographia (playlist)](https://www.youtube.com/watch?v=jTggu1HiKyY&list=PLX1bW_GeBRhDCHijCrMO5F-oHg52rRBpl) — **d̲e̲p̲l̲o̲y̲m̲e̲n̲t̲ ̲s̲t̲r̲a̲t̲e̲g̲i̲e̲s̲,̲ ̲r̲o̲l̲l̲i̲n̲g̲ ̲u̲p̲d̲a̲t̲e̲,̲ ̲r̲e̲c̲r̲e̲a̲t̲e̲**: Videos 18 - 20<br>• Health probes (liveness/readiness) — will be explained live. | ➙ Add resource requests/limits and health probes to an app. Perform an image update. Roll back to the previous version. Intentionally create one safe failure (for example, an incorrect image tag). Diagnose it using events and logs, then fix it.<br>➙ Write a short incident report: symptom, evidence, root cause and resolution. |
| Week 30 |  Kubernetes configuration and practical review |  • [Kubernetes fundamentals — Codographia (playlist)](https://www.youtube.com/watch?v=jTggu1HiKyY&list=PLX1bW_GeBRhDCHijCrMO5F-oHg52rRBpl) — **m̲u̲l̲t̲i̲-̲c̲o̲n̲t̲a̲i̲n̲e̲r̲ ̲P̲o̲d̲s̲**: Videos 21 - 22; **I̲n̲g̲r̲e̲s̲s̲ ̲(̲o̲p̲t̲i̲o̲n̲a̲l̲)̲**: Videos 23 - 27 | ➙ Deploy an application with at least two components if feasible (for example, frontend and API). Use separate Deployments and Services. Organize resources in a namespace. Add configuration using ConfigMaps. Scale one Deployment and observe the change.<br>➙ Document the architecture and commands used.|
| Week 31 |  Helm |  • [Helm Mini Course (playlist)](https://www.youtube.com/watch?v=x77NzZxj670&list=PLSwo-wAGP1b8svO5fbAr7ko2Buz6GuH1g&index=2) — **i̲n̲s̲t̲a̲l̲l̲,̲ ̲f̲i̲n̲d̲i̲n̲g̲ ̲c̲h̲a̲r̲t̲s̲,̲ ̲v̲a̲l̲u̲e̲s̲.̲y̲a̲m̲l̲,̲ ̲t̲e̲m̲p̲l̲a̲t̲e̲s̲,̲ ̲i̲n̲s̲t̲a̲l̲l̲/̲u̲p̲g̲r̲a̲d̲e̲/̲r̲o̲l̲l̲b̲a̲c̲k̲**: Parts 1 - 15| ➙ Create or start from a simple Helm chart. Move image, replica count and service configuration into `values.yaml`. Render templates locally and inspect the output. Install the chart in the local cluster. Change a value and upgrade the release. Roll back or uninstall cleanly. |
| Week 32 |  Kustomize and Kubernetes development workflows |  • [Kustomize, Tilt and Kluctl — DevOps Directive (chapters 4:14–5:25)](https://www.youtube.com/watch?v=2T86xAtR6Fo&t=17184s) — **T̲i̲l̲t̲**: 4:14:59 - 4:35:42; **K̲u̲s̲t̲o̲m̲i̲z̲e̲,̲ ̲H̲e̲l̲m̲,̲ ̲K̲l̲u̲c̲t̲l̲**: 4:46:24 - 5:25:14; **d̲e̲b̲u̲g̲g̲i̲n̲g̲**: 4:35:42 - 4:46:24 | ➙ Take the Week 30 manifests. Create a Kustomize base. Create a `dev` overlay with a smaller replica count and development settings. Create a second overlay with different non-secret configuration. Render both overlays and compare the output.<br>➙ Write a short comparison: when would you choose Helm and when Kustomize? Optional exploration: follow the assigned Tilt or Kluctl section and document one useful feature. Do not require all three tools to be mastered. |
| Week 33 |  GitOps and Argo CD |  • [Argo CD — TechWorld with Nana](https://www.youtube.com/watch?v=MeU5_k9ssrs) — **G̲i̲t̲O̲p̲s̲ ̲c̲o̲n̲c̲e̲p̲t̲s̲,̲ ̲A̲r̲g̲o̲C̲D̲ ̲w̲o̲r̲k̲f̲l̲o̲w̲,̲ ̲b̲e̲n̲e̲f̲i̲t̲s̲,̲ ̲a̲c̲c̲e̲s̲s̲ ̲c̲o̲n̲t̲r̲o̲l̲**: 0:00 - 24:45; **h̲a̲n̲d̲s̲-̲o̲n̲ ̲d̲e̲m̲o̲**: 24:45 - end | ➙ Install Argo CD in a local cluster by following the instructor's approved guide. Create a Git repository containing the Kubernetes manifests or Helm chart. Configure an Argo CD Application pointing to that repository. Sync the application. Change a replica count in Git and observe reconciliation.<br>➙ Document what happens when the live cluster differs from Git. Keep credentials and admin passwords out of the repository.|
| Week 34 |  Prometheus, Grafana and observability |  • [Prometheus & Grafana — Prometheus FULL Course](https://www.youtube.com/watch?v=zZcxdWJ_tRc) — **C̲o̲m̲p̲o̲s̲e̲ ̲m̲o̲n̲i̲t̲o̲r̲i̲n̲g̲**: Module 1, 3:40 - 13:28; **G̲r̲a̲f̲a̲n̲a̲ ̲d̲a̲s̲h̲b̲o̲a̲r̲d̲**: Module 3, 56:40 - 1:53:32; **P̲r̲o̲m̲e̲t̲h̲e̲u̲s̲ ̲&̲ ̲G̲r̲a̲f̲a̲n̲a̲ ̲o̲n̲ ̲K̲u̲b̲e̲r̲n̲e̲t̲e̲s̲**: Module 4, 1:53:32 - 2:18:15; **a̲r̲c̲h̲i̲t̲e̲c̲t̲u̲r̲e̲**: Module 5, 2:18:15 - 2:22:36; **P̲r̲o̲m̲Q̲L̲ ̲(̲r̲e̲f̲e̲r̲e̲n̲c̲e̲)̲**: Module 2, 13:28 - 56:40; **M̲y̲S̲Q̲L̲ ̲e̲x̲p̲o̲r̲t̲e̲r̲ ̲(̲o̲p̲t̲i̲o̲n̲a̲l̲)̲**: Module 6, 2:22:36 - 2:54:46 | ➙ Deploy a sample application and a suitable metrics endpoint/exporter in a local environment. Configure Prometheus to scrape metrics. Connect Grafana to Prometheus. Create a dashboard with at least 3 useful panels. Create one simple alert or document an alert rule.<br>➙ Include a short note explaining what action an operator should take when the alert fires. |
| Week 35 |  Graduation project demo and review |  All project-related resources. | ➙ Graduation project: a small web application deployed through an automated pipeline to a local Kubernetes cluster. Required: source code in GitHub, branch and Pull Request workflow, Dockerfile and container image, GitHub Actions pipeline that runs checks and builds the image, Kubernetes manifests, Helm chart or Kustomize configuration, Argo CD GitOps deployment, Prometheus and Grafana monitoring, README and architecture diagram, and security basics (no committed secrets, sensible permissions, documented configuration).<br>➙ Demo: 5–7 minutes per team during the session, followed by questions. If the number of teams is large, use a separate demo day or recorded demos. |

In this stage, you can deploy and operate a containerized application on Kubernetes, package releases and reconcile deployments from Git, monitor a service, and present an end-to-end workflow.

> More to be added and we will try to update this roadmap with the latest resources.

---

## 3. Definition of success for the season

By the end of Week 35, a successful member should be able to:

- Use Linux to inspect and operate a basic server.
- Explain basic networking and troubleshoot common connectivity issues.
- Collaborate through Git branches and Pull Requests.
- Write simple Bash automation.
- Build and run Docker images and multi-container applications.
- Create a basic CI pipeline with GitHub Actions.
- Explain core AWS concepts and perform a controlled introductory lab.
- Provision simple infrastructure with Terraform.
- Configure a Linux machine with Ansible.
- Deploy and troubleshoot an application on local Kubernetes.
- Package an application using Helm or Kustomize.
- Explain and demonstrate a basic Argo CD GitOps workflow.
- Build a basic Prometheus/Grafana monitoring setup.
- Present a documented end-to-end project and explain the decisions made.

**The graduation standard is not "watched all the videos". It is "can explain, reproduce, troubleshoot and document the workflow".**

---

If you need to ask any questions or clarifications for some topic, don't hesitate to ask us:

- [Mohamed Ahmed Khalil](https://github.com/mohammd-khalil): Cloud & DevOps circle **Head**.
