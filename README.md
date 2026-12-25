<a id="top"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img src="./assets/header-dark.svg" width="100%" alt="Karla Dedios, Computer Engineering and Informatics student at Universidad Andrés Bello, Chile. Cybersecurity intern preparing for CompTIA Security+. Interests: security, software development, networks and systems." />
</picture>

<br />

<b>English</b> · <a href="https://github.com/godcrafted/godcrafted/blob/main/README.es.md">Español</a>

<a href="#about"><code>whoami</code></a> &nbsp;
<a href="#now"><code>now</code></a> &nbsp;
<a href="#security"><code>security</code></a> &nbsp;
<a href="#projects"><code>projects</code></a> &nbsp;
<a href="#skills"><code>skills</code></a> &nbsp;
<a href="#contact"><code>contact</code></a>

</div>

<a id="about"></a>

## `$ whoami`

I'm Karla, a Computer Engineering & Informatics student at Universidad Andrés Bello (Chile), currently completing my professional internship in a cybersecurity unit.

I like understanding how systems work and how to protect them, and I practice by building small, tested tools. I haven't picked a single specialization yet, so I keep learning across security, networks, software development and cloud.

I'm interested in international and remote opportunities.

**Languages:** Spanish (native) · Korean (fluent) · English (advanced)

<a id="now"></a>

## `$ cat now.log`

- **Cybersecurity internship:** supporting security monitoring and analysis, vulnerability management, security-event review and documentation.
- **Preparing for** CompTIA Security+.
- **Building** PetConnect, a mobile app for pets, currently in closed beta.
- **Practicing** with hands-on labs and intentionally vulnerable apps such as DVWA.

<a id="security"></a>

## `$ security --in-practice`

| Area | Where it shows up |
| --- | --- |
| **Monitoring & detection** | Support for security monitoring and event review during my internship · Security Log Analyzer flags IPs with repeated failed SSH logins |
| **Vulnerability management** | Support for vulnerability management during my internship · web vulnerability practice in DVWA |
| **Availability** | Network Service Monitor checks that configured services respond and tracks response times |
| **Secure habits** | Fictional data in every test and sample · tools scoped to explicitly configured targets · automated tests before deploying |
| **Documentation** | Security documentation during my internship · clear READMEs for every project |

<a id="projects"></a>

## `$ ls projects/ --featured`

<a href="https://github.com/godcrafted/focuslab-student-dashboard">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/projects/focuslab-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/projects/focuslab-light.svg" />
    <img src="./assets/projects/focuslab-dark.svg" width="100%" alt="Project 01: FocusLab, Student Dashboard (React, Vite). CI/CD" />
  </picture>
</a>

An academic productivity app with task management, a monthly calendar, a Pomodoro timer, statistics and light/dark mode. Tests run and the site deploys to GitHub Pages through GitHub Actions.

> **Security angle:** every change passes automated tests in CI before it reaches the public site.

<a href="https://godcrafted.github.io/focuslab-student-dashboard/"><img src="./assets/buttons/demo.svg" height="34" alt="Live demo" /></a>&nbsp;
<a href="https://github.com/godcrafted/focuslab-student-dashboard"><img src="./assets/buttons/code.svg" height="34" alt="View code" /></a>

<a href="https://github.com/godcrafted/security-log-analyzer">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/projects/security-log-analyzer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/projects/security-log-analyzer-light.svg" />
    <img src="./assets/projects/security-log-analyzer-dark.svg" width="100%" alt="Project 02: Security Log Analyzer (Python). Detection" />
  </picture>
</a>

A local tool that parses SSH (`sshd`) authentication logs: it counts failed and successful logins, groups failures by IP and target user, flags IPs that reach a configurable threshold and exports JSON reports. No external dependencies; tested with fictional sample logs.

> **Security angle:** detects possible brute-force patterns, and the logs are processed locally without leaving the machine.

<a href="https://github.com/godcrafted/security-log-analyzer"><img src="./assets/buttons/code.svg" height="34" alt="View code" /></a>&nbsp;
<a href="https://github.com/godcrafted/security-log-analyzer/tree/main/tests"><img src="./assets/buttons/tests.svg" height="34" alt="Tests" /></a>

<a href="https://github.com/godcrafted/network-service-monitor">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/projects/network-service-monitor-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/projects/network-service-monitor-light.svg" />
    <img src="./assets/projects/network-service-monitor-dark.svg" width="100%" alt="Project 03: Network Service Monitor (Python). Availability" />
  </picture>
</a>

Checks whether explicitly configured TCP services accept connections, measures response times and saves JSON reports. By design it doesn't discover hosts or scan ports, and its tests use simulated connections.

> **Security angle:** availability is one of the three pillars of security (confidentiality, integrity, availability), and the tool only touches targets that were explicitly authorized.

<a href="https://github.com/godcrafted/network-service-monitor"><img src="./assets/buttons/code.svg" height="34" alt="View code" /></a>&nbsp;
<a href="https://github.com/godcrafted/network-service-monitor/tree/main/tests"><img src="./assets/buttons/tests.svg" height="34" alt="Tests" /></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/projects/petconnect-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/projects/petconnect-light.svg" />
  <img src="./assets/projects/petconnect-dark.svg" width="100%" alt="Project 04: PetConnect (React, TypeScript). Mobile, beta" />
</picture>

A mobile app for pet wellbeing, community and services, with a social map, walks and alerts. Built with React, TypeScript, Vite, Tailwind CSS, Capacitor and Supabase.

<img src="./assets/buttons/private.svg" height="34" alt="Private repository, closed beta" />

### Team projects

| Project | Stack | My contribution |
| --- | --- | --- |
| [Gym Routine Manager](https://github.com/godcrafted/gestion-rutinas-gimnasio) | Java Swing · MySQL | Backend logic, Observer pattern, MySQL access and the routine-generation window |
| Sabores Urbanos | React · Node.js · MongoDB | Customers and tables modules of a restaurant-management system |

<a id="skills"></a>

## `$ cat skills.txt`

| Area | Tools |
| --- | --- |
| **Languages** | Java · JavaScript · HTML · CSS · Python |
| **Development** | React · Node.js · Java Swing |
| **Databases** | MySQL · MongoDB |
| **Systems & networks** | Linux · Windows · TCP/IP fundamentals |
| **Tools** | Git · GitHub · GitHub Actions · Bash · Apache NetBeans |
| **Security** | Log analysis · security monitoring and event review · vulnerability management fundamentals · web vulnerability practice (DVWA) |

## `$ git stats --profile`

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=godcrafted&show_icons=true&hide_border=false&bg_color=0E1A21&border_color=1E3440&title_color=56D4E4&icon_color=56D4E4&text_color=BFD3D8&border_radius=8" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api?username=godcrafted&show_icons=true&hide_border=false&bg_color=FFFFFF&border_color=CFE0E4&title_color=0A7584&icon_color=0A7584&text_color=33454A&border_radius=8" />
  <img height="160" src="https://github-stats-extended.vercel.app/api?username=godcrafted&show_icons=true&hide_border=false&bg_color=0E1A21&border_color=1E3440&title_color=56D4E4&icon_color=56D4E4&text_color=BFD3D8&border_radius=8" alt="GitHub stats" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=godcrafted&layout=compact&bg_color=0E1A21&border_color=1E3440&title_color=56D4E4&text_color=BFD3D8&border_radius=8" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=godcrafted&layout=compact&bg_color=FFFFFF&border_color=CFE0E4&title_color=0A7584&text_color=33454A&border_radius=8" />
  <img height="160" src="https://github-stats-extended.vercel.app/api/top-langs/?username=godcrafted&layout=compact&bg_color=0E1A21&border_color=1E3440&title_color=56D4E4&text_color=BFD3D8&border_radius=8" alt="Most used languages in public repositories" />
</picture>

</div>

<sub>Cards generated by an external service. Languages reflect code in public repositories, not skill level.</sub>

<a id="contact"></a>

## `$ contact`

<p align="center">
  <a href="https://www.linkedin.com/in/karla-dedios-adrianzen-4596352ab"><img src="./assets/icons/linkedin.svg" width="44" height="44" alt="LinkedIn" /></a>&nbsp;&nbsp;
  <a href="mailto:kdediosadrianzen@gmail.com"><img src="./assets/icons/mail.svg" width="44" height="44" alt="Email" /></a>&nbsp;&nbsp;
  <a href="https://github.com/godcrafted"><img src="./assets/icons/github.svg" width="44" height="44" alt="GitHub" /></a>
</p>

<p align="center"><sub><a href="#top">↑ back to top</a></sub></p>
