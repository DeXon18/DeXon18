<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeXon18/DeXon18/output/galaga-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DeXon18/DeXon18/output/galaga-contribution-graph.svg">
  <img alt="Gráfico de contribuciones de GitHub con estilo Galaga" src="https://raw.githubusercontent.com/DeXon18/DeXon18/output/galaga-contribution-graph.svg">
</picture>

---

<div align="center">

# 👋 ¡Hola! Soy DeXon

### Software industrial · Automatización · Self-hosting

*Construyo herramientas para resolver problemas reales.*

</div>

---

## 💻 Sobre mí

Mi día a día está entre el desarrollo de software, el soporte técnico de ingeniería y la automatización. Trabajo con herramientas para gestionar licencias industriales, simplificar procedimientos de soporte y eliminar tareas que no deberían seguir haciéndose a mano.

Fuera del trabajo, sigo haciendo prácticamente lo mismo: servidores, programación, domótica, inteligencia artificial y algún que otro experimento que termina convirtiéndose en un proyecto.

Lo que más disfruto es ver cómo una idea se convierte en una herramienta que alguien utiliza de verdad.

## 🚀 Proyectos públicos

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DeXon18/DX-License-Manager">🛡️ DX License Manager</a></h3>
      <p>Portal web para centralizar la gestión técnica y la auditoría de licencias industriales de Siemens y Moldex3D.</p>
      <p><code>Laravel</code> · <code>PHP</code> · <code>MariaDB</code> · <code>n8n</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DeXon18/Proxmox-Tool-Suite">🖥️ Proxmox Tool Suite</a></h3>
      <p>Menú interactivo para administrar contenedores LXC y realizar tareas de mantenimiento de Proxmox VE.</p>
      <p><code>Bash</code> · <code>Linux</code> · <code>Proxmox VE</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DeXon18/DX-Composite-Manager">🔐 DX Composite Manager</a></h3>
      <p>Herramientas para obtener identificadores de máquina utilizados en licencias de software industrial, con utilidades para usuarios y soporte técnico.</p>
      <p><code>PowerShell</code> · <code>Bash</code> · <code>Batch</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DeXon18/ATS-License-Switch">🔄 ATS License Switch</a></h3>
      <p>Utilidad de ATS Global Spain para cambiar entre servidores de licencias locales y cloud de Designcenter NX y Simcenter 3D.</p>
      <p><code>PowerShell</code> · <code>Windows</code> · <code>Siemens</code></p>
    </td>
  </tr>
</table>

Estos repositorios incluyen proyectos propios y herramientas desarrolladas en el contexto de mi actividad profesional.

---

## 🏠 Mi infraestructura · WTR-Core

Mantengo mi propia infraestructura self-hosted sobre **Proxmox VE**. No es un laboratorio de montar algo durante una tarde y apagarlo después: son servicios reales que utilizo a diario.

```mermaid
flowchart TD
    W["WTR-Core · Proxmox VE"] --> V["Virtualización · LXC y VM"]
    W --> Z["Almacenamiento · ZFS"]
    W --> B["Protección · Proxmox Backup Server"]
    V --> D["Docker y servicios"]
    D --> S["Domótica · Automatización · Multimedia · DNS"]
    W --> R["Acceso remoto y publicación de servicios"]
```

<sub>Esquema conceptual de las áreas del laboratorio, no de su topología de red.</sub>

Entre las herramientas que utilizo están Home Assistant, n8n, Immich, Plex, Pi-hole, Cloudflare Tunnel y Tailscale.

También me ha tocado hacer la parte menos vistosa: recuperar servicios después de un fallo de almacenamiento, evacuar contenedores, aislar un pool ZFS dañado y validar copias y restauraciones antes de devolver los servicios a producción.

Me gusta que las cosas funcionen sin tener que estar encima. Si necesito intervenir continuamente, algo está mal planteado.

---

## 🧪 Mi taller de proyectos

Además de lo que publico en GitHub, trabajo en proyectos propios de monitorización, desarrollo web, automatización e integración de inteligencia artificial.

También desarrollo herramientas internas para soporte técnico, entre ellas utilidades de consulta y diagnóstico de licencias FlexNet y Siemens.

Parte de ese trabajo permanece en repositorios privados. Prefiero mantenerlo así cuando el código, los datos o el contexto del proyecto no son públicos.

---

## 🛠️ Tecnologías y herramientas

**Desarrollo y scripting**

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)

**Sistemas e infraestructura**

![Proxmox VE](https://img.shields.io/badge/Proxmox%20VE-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenZFS](https://img.shields.io/badge/OpenZFS-2C5BB4?style=flat-square&logo=openzfs&logoColor=white)
![PBS](https://img.shields.io/badge/Proxmox%20Backup%20Server-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

**Automatización y datos**

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Software industrial**

![Siemens](https://img.shields.io/badge/Siemens-009999?style=flat-square&logo=siemens&logoColor=white)
![Designcenter NX](https://img.shields.io/badge/Designcenter%20NX-009999?style=flat-square)
![Simcenter 3D](https://img.shields.io/badge/Simcenter%203D-005F87?style=flat-square)
![Moldex3D](https://img.shields.io/badge/Moldex3D-ED1C24?style=flat-square)
![FlexNet](https://img.shields.io/badge/FlexNet-4B5563?style=flat-square)

---

## 🧠 Mi filosofía

> «Si algo es útil para ti, probablemente también lo sea para alguien más.
> Hazlo bien desde el principio, porque siempre fue primero para ti.»

Me gusta entender cómo funcionan las cosas, experimentar y aprender de los fallos. Intento que cada herramienta que publico tenga una finalidad clara, esté documentada y pueda utilizarse sin tener que adivinar cómo funciona.

---

<div align="center">

**DeXon**

*Always building. Always learning.*

<sub>Construyendo desde España 🇪🇸</sub>

</div>
