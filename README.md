<div align="center">

# 👨‍💻 Cristofer David Lozano Contreras

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2E9EF7&center=true&vCenter=true&width=600&lines=Backend+Developer+Junior;Microservicios+%7C+DDD+%2B+Hexagonal;Spring+Boot+3+%7C+Kafka+%7C+Docker)](https://git.io/typing-svg)

**Líder de Capysoft** · Neiva, Huila, Colombia 🇨🇴 · Tecnólogo ADSO (SENA), en etapa productiva

[![Email](https://img.shields.io/badge/Email-cristoferlozano233%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:cristoferlozano233@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cristofer_Lozano-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/cristofer-lozano-490918385)

</div>

---

## 👨‍💻 Sobre mí

- 🧱 Backend junior en **Java y Spring Boot**, con DDD, arquitectura hexagonal y Kafka
- 💼 En prácticas, diseñando la plataforma de una distribuidora mayorista como **monolito modular**
- 📐 Trabajo con **SDD** (documento y decido con ADR antes de construir) y **TDD** (la prueba primero)

## 🛠️ Stack

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Liquibase](https://img.shields.io/badge/Liquibase-2962FF?style=for-the-badge&logo=liquibase&logoColor=white)
<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white)
<br/>
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)

</div>

---

## 🚀 Proyectos

### 🎟️ TuEvento

<div align="center">

[![Repo](https://img.shields.io/badge/GitHub-TuEvento-181717?style=for-the-badge&logo=github)](https://github.com/lozano2303/TuEvento)
[![Release](https://img.shields.io/github/v/tag/lozano2303/TuEvento?style=for-the-badge&label=release&sort=semver)](https://github.com/lozano2303/TuEvento/tags)
[![Status](https://img.shields.io/badge/status-entregado_(SENA_2026)-brightgreen?style=for-the-badge)](https://github.com/lozano2303/TuEvento)

<img src="assets/tuevento-sillas.gif" width="560" alt="Demo de TuEvento: selección de sillas en tiempo real"/>

<sub>[▶️ Ver el demo completo](https://drive.google.com/file/d/1JQwpBJMLQlUPd2DGHQo5i_C7UzpmvF-B/view?usp=drive_link)</sub>

</div>

Plataforma de eventos y venta de boletas, proyecto final de ADSO hecho con **Capysoft**.

- 🧩 **6 microservicios** Spring Boot con DDD hexagonal detrás de un API Gateway
- 🔁 Compra de boletas como **saga con Kafka** y outbox transaccional
- ⚡ **Sillas en tiempo real** por WebSocket, web en React y app en Expo
- 🚀 CI con SonarQube y despliegue en un VPS con Docker

<details>
<summary><b>🎯 Ver arquitectura</b></summary>

```mermaid
graph TB
    A[React Web] --> GW[API Gateway]
    B[Expo Mobile] --> GW
    GW --> ID[identity]
    GW --> CAT[catalog]
    GW --> COM[commerce]
    GW --> ST[storage]
    GW --> NO[notification]
    GW --> GEO[geolocation]
    ID & CAT & COM & NO & GEO <--> K{{Kafka}}
    ID & CAT & COM & ST & NO & GEO --> PG[(PostgreSQL)]
    COM --> PS[CapySoft Payment Sandbox]
```

</details>

### 💳 CapySoft Payment Sandbox

<div align="center">

[![Repo](https://img.shields.io/badge/GitHub-capysoft--payment--sandbox-181717?style=for-the-badge&logo=github)](https://github.com/lozano2303/capysoft-payment-sandbox)
[![Release](https://img.shields.io/github/v/release/lozano2303/capysoft-payment-sandbox?style=for-the-badge&label=release)](https://github.com/lozano2303/capysoft-payment-sandbox/releases)
[![GHCR](https://img.shields.io/badge/imagen-GHCR-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/lozano2303/capysoft-payment-sandbox/pkgs/container/capysoft-payment-sandbox)

</div>

Pasarela de pagos de prueba para que cualquier sistema integre sus cobros sin mover dinero real. Nació en TuEvento y hoy es un proyecto independiente.

- 🖥️ Checkout hospedado para web y móvil, con el ciclo completo del pago
- ✍️ Webhooks firmados con **HMAC-SHA256**, outbox y reintentos
- 🐳 Lista para usar como imagen Docker en GitHub Container Registry

---

## 📊 GitHub

<div align="center">

<img height="170em" src="https://github-readme-stats.vercel.app/api?username=lozano2303&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117"/>
<img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=lozano2303&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0d1117"/>

</div>
