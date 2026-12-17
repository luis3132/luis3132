<h1 align="center">Hola, soy Luis Andrés González 👋</h1>

<p align="center">
  <b>Ingeniero de Sistemas · Desarrollador Full Stack</b><br/>
  Java/Spring Boot · Rust/Tauri · React/Next.js · Kotlin
</p>

<p align="center">
  <a href="mailto:luisangoco26@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/luis-andres-gonzalez-corzo-354498238/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://www.instagram.com/luisagzc/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
</p>

---

## 🧑‍💻 Sobre mí

Desarrollador full stack con **más de 3 años** llevando software a producción. Diseño, construyo y opero sistemas de punta a punta: una **plataforma SaaS multi-tenant** con licencias firmadas, aprovisionamiento automático por cliente, pagos y facturación electrónica, y una **billetera de identidad digital** bajo el estándar europeo EUDI.

Integro **LLM** en productos reales con agentes, herramientas y servidores **MCP**, y mantengo **librerías open-source** para Tauri y React con **más de 4000 descargas**.

- 🎓 Ingeniero de Sistemas — Universidad Industrial de Santander
- 🌎 Bucaramanga, Colombia · Español nativo · Inglés C1
- 🎵 🏎️ Fuera del código: música y autos

---

## 🚀 En qué estoy ahora

- 🪪 **EUDI Wallet** — identidad digital europea para Android con Tauri + Kotlin (Corporación Avance)
- ☁️ **[NeoGestify](https://neogestify.com)** — SaaS de software para comercios: POS, inventario, restaurantes y parqueaderos
- 🤖 **Control Code** — entorno de desarrollo para agentes de IA de código
- 🦀 Plugins de Tauri para hardware de punto de venta: impresoras térmicas y básculas

---

## 💼 Experiencia

### Ingeniero de Software · Corporación Avance
`Ene 2026 — Actualidad`

Billetera de identidad digital europea (**EUDI Wallet**) para Android, siguiendo el marco **ARF** de la Unión Europea.

- Protocolos **OpenID4VCI** y **OID4VP** para emitir y presentar credenciales verificables (PID, mDL)
- Autenticación biométrica y por PIN con almacenamiento seguro en **Tauri Stronghold**
- Ecosistema con **Docker Compose**: Wallet Provider, Keycloak (PID Issuer), Trusted List Provider y Verifier tras **HAProxy**
- Plugin propio de Tauri en **Rust** con puente nativo a **Kotlin** y más de 25 comandos para emisión remota y presentación por proximidad (QR/NFC)

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
</p>

### Desarrollador Full Stack · [NeoGestify](https://neogestify.com)
`Nov 2025 — Actualidad` · 🌐 [neogestify.com](https://neogestify.com)

Plataforma SaaS de licencias y suscripciones para comercios. Las aplicaciones (Inventario, Restaurante, Parqueadero) se instalan en los equipos del negocio y funcionan sin internet, o corren en la nube de NeoGestify.

- **Licencias seguras:** paquetes y licencias firmados con **Ed25519** y verificados en cada equipo, rotación de emergencia de la clave sin cortar el servicio y tiempo firmado por el servidor
- **Nube multi-tenant:** servicios en Rust que crean una base de datos y un contenedor por cliente, despliegues por fases (1 → 25 % → 50 % → 100 %) con reversión, nginx con subdominio por cliente, PgBouncer y Cloudflare
- **Cobro y facturación:** motor de precios único, pagos por QR **Bre-B** con conciliación automática y venta de facturación electrónica **DIAN**
- **Asistente con IA:** agente con herramientas y tres proveedores intercambiables (Anthropic, Gemini, OpenAI/Ollama), con las mismas herramientas expuestas como **servidor MCP**
- **Launcher de escritorio** en Tauri con actualizaciones firmadas para Windows y Linux, y plugins Java cargados con **PF4J**

<p>
  <img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=next.js&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white" />
  <img src="https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white" />
</p>

### Ingeniero de Software Freelance
`Ago 2024 — Mar 2025`

Sistema de gestión de inventario full stack para una tienda de ropa, de la arquitectura al despliegue.

- Gestión de inventario y stock
- Facturación y seguimiento de ventas
- Base de datos de clientes
- API REST con consultas optimizadas para las operaciones de inventario
- Interfaz táctil para entornos de punto de venta

<p>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/TailwindCSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
</p>

### Desarrollador Full Stack · Grupo CALUMET, UIS
`Jul 2023 — Ago 2025`

Desarrollo de **COMA**, la plataforma institucional usada por cientos de docentes y estudiantes de la UIS.

- Más de 10 módulos de frontend y backend
- Interfaces con HTML, CSS, JavaScript y Bootstrap; backend con Java, JSP y MySQL
- **Reingeniería del módulo de acreditación ABET** (trabajo de grado): rediseño de la arquitectura y de la base de datos, gestión de rúbricas y análisis de competencias
- Despliegue con Docker y NGINX, en sprints SCRUM con TDD y un equipo de 5+ personas

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/JSP-007396?style=flat-square&logo=java&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white" />
</p>

---

## 📦 Open source

| Proyecto | Qué hace | Stack |
|---|---|---|
| 🖨️ [**tauri-plugin-thermal-printer**](https://github.com/luis3132/tauri-plugin-thermal-printer) | Impresoras térmicas ESC/POS en apps Tauri, en escritorio y Android. **3600+ descargas · ⭐ 31** | Rust · Tauri v2 |
| ⚖️ [**tauri-plugin-weighing-scale**](https://github.com/luis3132/tauri-plugin-weighing-scale) | Lectura de básculas por serie, USB y Bluetooth en escritorio, Android e iOS, con drivers JSON actualizables desde un catálogo firmado y un simulador | Rust · Tauri v2 |
| 🤖 [**Control Code**](https://github.com/luis3132/ControlCode) | Entorno de desarrollo para agentes de IA: Claude Code, Codex, OpenCode, Gemini CLI y Kimi Code en terminales reales, con git, navegador, skills y una flota de agentes en segundo plano orquestables por CLI y MCP | Rust · Tauri · React 19 |
| 🖱️ [**GnoHub**](https://github.com/luis3132/GnoHub) | Alternativa a Logitech G Hub para Linux: macros, reasignación de botones, perfiles por juego y control de DPI y LED | Rust |
| 📱 [**WebAnywhere**](https://github.com/luis3132/WebAnywhere) | La pantalla del móvil en la del carro por Wi-Fi local, sin instalar nada en el vehículo: H.264 por hardware y fMP4 por Media Source Extensions | Kotlin · Ktor · React |
| 🎨 **neogestify-ui-components** | Librería de más de 25 componentes React con temas claro/oscuro, editor de mapas de espacios táctil y más de 80 iconos SVG. **600+ descargas** | React · TailwindCSS 4 |
| 📂 [**fileRepository**](https://github.com/luis3132/fileRepository) | Servicio de subida y alojamiento de archivos con enlaces directos para compartir | Next.js · TypeScript |
| 👜 [**ZELEV**](https://github.com/luis3132/zelev) | Gestión de pedidos y ventas para una marca de bolsos: roles con JWT + cookies, historial de ventas, reportes y estadísticas | Spring Boot · Next.js · MySQL · Docker |

### Otros proyectos

| Proyecto | Qué hace | Stack |
|---|---|---|
| 🚗 [**AutoLife**](https://github.com/luis3132/AutoLifeFE) ([backend](https://github.com/luis3132/AutoLifeBE)) | Historial completo de un vehículo durante toda su vida útil: accidentes, mantenimientos y reparaciones | Java · Spring Boot · TypeScript |
| 🏅 [**AI-Project**](https://github.com/luis3132/AI-Project) | Predicción con IA de qué países tienen más probabilidad de ganar medallas en los Juegos Olímpicos, a partir de datos históricos | Python · Jupyter |
| 🐇 [**TalleresSoftware3**](https://github.com/luis3132/TalleresSoftware3) | Primeros pasos con mensajería y orquestación de contenedores | Java · Docker · RabbitMQ · Kubernetes |
| ⚡ [**HPC**](https://github.com/luis3132/HPC) | Ejercicios de computación de alto rendimiento | C++ |

---

## 🏅 Certificaciones

<p>
  <a href="https://cert.efset.org/en/VXQBDY"><img src="https://img.shields.io/badge/EF_SET-English_C1_Advanced-0E7C86?style=for-the-badge" /></a>
  <a href="https://academy.claude.com/verify/a4c3ed8f528a2e6b015756a387bfdc5c"><img src="https://img.shields.io/badge/Anthropic-MCP:_Advanced_Topics-D97757?style=for-the-badge&logo=anthropic&logoColor=white" /></a>
  <a href="https://academy.claude.com/verify/904dd00aac168edf985bb82c7d259037"><img src="https://img.shields.io/badge/Anthropic-Intro_to_MCP-D97757?style=for-the-badge&logo=anthropic&logoColor=white" /></a>
  <a href="https://academy.claude.com/verify/1668ff495e358463e7864b4d2bdd54a8"><img src="https://img.shields.io/badge/Anthropic-Claude_Platform_101-D97757?style=for-the-badge&logo=anthropic&logoColor=white" /></a>
  <a href="https://academy.claude.com/verify/8be5570dc67333bd09d1dcefb38e8eab"><img src="https://img.shields.io/badge/Anthropic-Claude_Code_101-D97757?style=for-the-badge&logo=anthropic&logoColor=white" /></a>
  <a href="https://academy.claude.com/verify/594db7f53721aa303134d6040bbd2575"><img src="https://img.shields.io/badge/Anthropic-Claude_101-D97757?style=for-the-badge&logo=anthropic&logoColor=white" /></a>
</p>

---

## 🧠 Stack

**Lenguajes**<br/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" />

**Frameworks**<br/>
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
<img src="https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white" />
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white" />
<img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white" />
<img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
<img src="https://img.shields.io/badge/TailwindCSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" />

**Datos e infraestructura**<br/>
<img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />
<img src="https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white" />
<img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
<img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white" />
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />

**IA**<br/>
<img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" />
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" />

---

## 📊 GitHub

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=luis3132&show_icons=true&theme=chartreuse-dark&include_all_commits=true&count_private=true&hide_border=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=luis3132&layout=compact&langs_count=8&theme=chartreuse-dark&hide_border=true" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=luis3132&theme=chartreuse-dark&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/wakatime?username=luis3132&theme=chartreuse-dark&hide_border=true" alt="WakaTime" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=luis3132&style=flat-square&color=blue" alt="Visitas al perfil" />
</p>

---

<p align="center">⭐️ ¡Gracias por visitar mi perfil! Si te gusta algún proyecto, déjale una estrella.</p>
