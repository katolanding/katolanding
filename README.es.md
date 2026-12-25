<a id="top"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-es-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-es-light.svg" />
  <img src="./assets/header-es-dark.svg" width="100%" alt="Karla Dedios, estudiante de Ingeniería en Computación e Informática en la Universidad Andrés Bello, Chile. Práctica en ciberseguridad, preparando CompTIA Security+. Intereses: seguridad, desarrollo de software, redes y sistemas." />
</picture>

<br />

<a href="https://github.com/godcrafted">English</a> · <b>Español</b>

<a href="#sobre-mi"><code>whoami</code></a> &nbsp;
<a href="#ahora"><code>now</code></a> &nbsp;
<a href="#seguridad"><code>security</code></a> &nbsp;
<a href="#proyectos"><code>projects</code></a> &nbsp;
<a href="#habilidades"><code>skills</code></a> &nbsp;
<a href="#contacto"><code>contact</code></a>

</div>

<a id="sobre-mi"></a>

## `$ whoami`

Soy Karla, estudiante de Ingeniería en Computación e Informática en la Universidad Andrés Bello (Chile). Actualmente hago mi práctica profesional en una unidad de ciberseguridad.

Me gusta entender cómo funcionan los sistemas y cómo protegerlos, y practico construyendo herramientas pequeñas y probadas. Todavía no elijo una sola especialización, así que sigo aprendiendo de seguridad, redes, desarrollo de software y cloud.

Me interesan las oportunidades internacionales y el trabajo remoto.

**Idiomas:** español (nativo) · coreano (fluido) · inglés (avanzado)

<a id="ahora"></a>

## `$ cat now.log`

- **Práctica en ciberseguridad:** apoyo en monitoreo y análisis de seguridad, gestión de vulnerabilidades, revisión de eventos de seguridad y documentación.
- **Preparando** CompTIA Security+.
- **Desarrollando** PetConnect, una app móvil para mascotas, actualmente en beta cerrada.
- **Practicando** con laboratorios y aplicaciones vulnerables a propósito, como DVWA.

<a id="seguridad"></a>

## `$ security --in-practice`

| Área | Dónde se ve |
| --- | --- |
| **Monitoreo y detección** | Apoyo en monitoreo de seguridad y revisión de eventos durante mi práctica · Security Log Analyzer marca las IP con intentos fallidos repetidos de inicio de sesión SSH |
| **Gestión de vulnerabilidades** | Apoyo en gestión de vulnerabilidades durante mi práctica · práctica de vulnerabilidades web en DVWA |
| **Disponibilidad** | Network Service Monitor comprueba que los servicios configurados respondan y registra sus tiempos de respuesta |
| **Buenas prácticas** | Datos ficticios en todas las pruebas y ejemplos · herramientas limitadas a objetivos configurados explícitamente · pruebas automáticas antes de publicar |
| **Documentación** | Documentación de seguridad durante mi práctica · README claros en cada proyecto |

<a id="proyectos"></a>

## `$ ls projects/ --featured`

<a href="https://github.com/godcrafted/focuslab-student-dashboard">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/projects/focuslab-es-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/projects/focuslab-es-light.svg" />
    <img src="./assets/projects/focuslab-es-dark.svg" width="100%" alt="Proyecto 01: FocusLab, Student Dashboard (React, Vite). CI/CD" />
  </picture>
</a>

Aplicación de productividad académica con gestión de tareas, calendario mensual, temporizador Pomodoro, estadísticas y modo claro/oscuro. Las pruebas se ejecutan y el sitio se publica en GitHub Pages mediante GitHub Actions.

> **Enfoque de seguridad:** cada cambio pasa por pruebas automáticas en CI antes de llegar al sitio público.

<a href="https://godcrafted.github.io/focuslab-student-dashboard/"><img src="./assets/buttons/demo-es.svg" height="34" alt="Ver demo" /></a>&nbsp;
<a href="https://github.com/godcrafted/focuslab-student-dashboard"><img src="./assets/buttons/code-es.svg" height="34" alt="Ver código" /></a>

<a href="https://github.com/godcrafted/security-log-analyzer">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/projects/security-log-analyzer-es-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/projects/security-log-analyzer-es-light.svg" />
    <img src="./assets/projects/security-log-analyzer-es-dark.svg" width="100%" alt="Proyecto 02: Security Log Analyzer (Python). Detección" />
  </picture>
</a>

Herramienta local que analiza registros de autenticación SSH (`sshd`): cuenta los inicios de sesión fallidos y exitosos, agrupa los fallos por IP y por usuario, marca las IP que alcanzan un umbral configurable y exporta informes en JSON. Sin dependencias externas y probada con registros ficticios.

> **Enfoque de seguridad:** detecta posibles patrones de fuerza bruta, y los registros se procesan en el equipo, sin salir de él.

<a href="https://github.com/godcrafted/security-log-analyzer"><img src="./assets/buttons/code-es.svg" height="34" alt="Ver código" /></a>&nbsp;
<a href="https://github.com/godcrafted/security-log-analyzer/tree/main/tests"><img src="./assets/buttons/tests-es.svg" height="34" alt="Pruebas" /></a>

<a href="https://github.com/godcrafted/network-service-monitor">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/projects/network-service-monitor-es-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/projects/network-service-monitor-es-light.svg" />
    <img src="./assets/projects/network-service-monitor-es-dark.svg" width="100%" alt="Proyecto 03: Network Service Monitor (Python). Disponibilidad" />
  </picture>
</a>

Comprueba si los servicios TCP configurados explícitamente aceptan conexiones, mide los tiempos de respuesta y guarda informes en JSON. Por diseño no descubre equipos ni escanea puertos, y sus pruebas usan conexiones simuladas.

> **Enfoque de seguridad:** la disponibilidad es uno de los tres pilares de la seguridad (confidencialidad, integridad y disponibilidad), y la herramienta solo revisa objetivos autorizados explícitamente.

<a href="https://github.com/godcrafted/network-service-monitor"><img src="./assets/buttons/code-es.svg" height="34" alt="Ver código" /></a>&nbsp;
<a href="https://github.com/godcrafted/network-service-monitor/tree/main/tests"><img src="./assets/buttons/tests-es.svg" height="34" alt="Pruebas" /></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/projects/petconnect-es-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/projects/petconnect-es-light.svg" />
  <img src="./assets/projects/petconnect-es-dark.svg" width="100%" alt="Proyecto 04: PetConnect (React, TypeScript). Móvil, beta" />
</picture>

App móvil de bienestar, comunidad y servicios para mascotas, con mapa social, paseos y alertas. Desarrollada con React, TypeScript, Vite, Tailwind CSS, Capacitor y Supabase.

<img src="./assets/buttons/private-es.svg" height="34" alt="Repositorio privado, beta cerrada" />

### Proyectos en equipo

| Proyecto | Stack | Mi aporte |
| --- | --- | --- |
| [Gestión de rutinas de gimnasio](https://github.com/godcrafted/gestion-rutinas-gimnasio) | Java Swing · MySQL | Lógica del backend, patrón Observer, acceso a MySQL y la ventana de generación de rutinas |
| Sabores Urbanos | React · Node.js · MongoDB | Módulos de clientes y mesas de un sistema de gestión de restaurantes |

<a id="habilidades"></a>

## `$ cat skills.txt`

| Área | Herramientas |
| --- | --- |
| **Lenguajes** | Java · JavaScript · HTML · CSS · Python |
| **Desarrollo** | React · Node.js · Java Swing |
| **Bases de datos** | MySQL · MongoDB |
| **Sistemas y redes** | Linux · Windows · fundamentos de TCP/IP |
| **Herramientas** | Git · GitHub · GitHub Actions · Bash · Apache NetBeans |
| **Seguridad** | Análisis de registros · monitoreo y revisión de eventos de seguridad · fundamentos de gestión de vulnerabilidades · práctica de vulnerabilidades web (DVWA) |

## `$ git stats --profile`

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=godcrafted&show_icons=true&hide_border=false&bg_color=0E1A21&border_color=1E3440&title_color=56D4E4&icon_color=56D4E4&text_color=BFD3D8&border_radius=8" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api?username=godcrafted&show_icons=true&hide_border=false&bg_color=FFFFFF&border_color=CFE0E4&title_color=0A7584&icon_color=0A7584&text_color=33454A&border_radius=8" />
  <img height="160" src="https://github-stats-extended.vercel.app/api?username=godcrafted&show_icons=true&hide_border=false&bg_color=0E1A21&border_color=1E3440&title_color=56D4E4&icon_color=56D4E4&text_color=BFD3D8&border_radius=8" alt="Estadísticas de GitHub" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=godcrafted&layout=compact&bg_color=0E1A21&border_color=1E3440&title_color=56D4E4&text_color=BFD3D8&border_radius=8" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=godcrafted&layout=compact&bg_color=FFFFFF&border_color=CFE0E4&title_color=0A7584&text_color=33454A&border_radius=8" />
  <img height="160" src="https://github-stats-extended.vercel.app/api/top-langs/?username=godcrafted&layout=compact&bg_color=0E1A21&border_color=1E3440&title_color=56D4E4&text_color=BFD3D8&border_radius=8" alt="Lenguajes más usados en los repositorios públicos" />
</picture>

</div>

<sub>Tarjetas generadas por un servicio externo. Los lenguajes reflejan el código de los repositorios públicos, no el nivel de dominio.</sub>

<a id="contacto"></a>

## `$ contact`

<p align="center">
  <a href="https://www.linkedin.com/in/karla-dedios-adrianzen-4596352ab"><img src="./assets/icons/linkedin.svg" width="44" height="44" alt="LinkedIn" /></a>&nbsp;&nbsp;
  <a href="mailto:kdediosadrianzen@gmail.com"><img src="./assets/icons/mail.svg" width="44" height="44" alt="Correo" /></a>&nbsp;&nbsp;
  <a href="https://github.com/godcrafted"><img src="./assets/icons/github.svg" width="44" height="44" alt="GitHub" /></a>
</p>

<p align="center"><sub><a href="#top">↑ volver arriba</a></sub></p>
