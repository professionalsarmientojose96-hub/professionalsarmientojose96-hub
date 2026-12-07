### Hola, soy José Sarmiento Campos 👋

Desarrollador en **Ciudad de México** enfocado en **seguridad** y **análisis de datos**. Hago herramientas
que leen lo que pasa en un equipo y lo explican **en español**, cuidando la privacidad desde el diseño:
exportaciones anonimizadas, demos con datos sintéticos y nada de registros reales en los repos.

---

### 👁️ La familia de los ojos vigilantes

Analizadores de registros que detectan problemas de salud y actividad sospechosa, explican qué significa
cada hallazgo y qué hacer, y generan un reporte HTML con semáforo, gráficas y resumen ejecutivo en PDF.

| Proyecto | Plataforma | Qué hace | Estado | Demo |
|---|---|---|---|---|
| **[AWELA](https://github.com/professionalsarmientojose96-hub/Advanced_Windows_Event_Log_Analyzer)** — *Advanced Windows Event Log Analyzer* | Windows | Lee el Visor de eventos (System, Application, Security): pantallazos azules, fallas de disco, contraseñas adivinadas, cuentas nuevas, logs borrados | `4.0.1 LTS` | [Ver reporte →](https://professionalsarmientojose96-hub.github.io/Advanced_Windows_Event_Log_Analyzer/) |
| **[AWELO](https://github.com/professionalsarmientojose96-hub/AWELO)** — *A Watchful Eye on Linux Operations* | Linux | Lee journald, `auth.log` y `secure`: kernel panic, servicios caídos, apagados inesperados, fuerza bruta por SSH, sudo, cron | `4.0.1 LTS` | [Ver reporte →](https://professionalsarmientojose96-hub.github.io/AWELO/) |
| **[PADRINO](https://github.com/professionalsarmientojose96-hub/PADRINO)** — *Platform Audit, Detection & Response for Infrastructure, Nodes & Operations* | Windows + Linux | Une AWELA y AWELO en un núcleo común: un solo comando `padrino` para los dos sistemas, con los mismos hallazgos comprobados por pruebas de equivalencia. Desde la 0.2 guarda el análisis de cada equipo **sin sus registros**, y la versión Pro los une en un reporte de flota que encuentra lo que solo se ve con todos juntos, como la misma IP intentando entrar a varios equipos. *Open core* bajo MIT; en Pro siguen el historial, las alertas y el panel | `0.2` | [Ver reportes →](https://professionalsarmientojose96-hub.github.io/PADRINO/) |

Detrás de cada una: tests automatizados, CI en Windows y en Linux (Ubuntu, Debian y Fedora), releases
versionados y demos publicadas solas en GitHub Pages.

---

### 📊 Datos

| Proyecto | Qué hace | Demo |
|---|---|---|
| **[Vulnerabilidades con SQL](https://github.com/professionalsarmientojose96-hub/vulnerabilidades-sql)** | Base local de CVE que junta NVD, CISA KEV y FIRST EPSS en DuckDB, con consultas y hallazgos: la mitad de las vulnerabilidades explotadas se confirma en menos de una semana. En Python y SQL | — |
| **[Inflación personal](https://github.com/professionalsarmientojose96-hub/inflacion_personal)** | Calcula tu inflación según lo que gastas de verdad y la compara con la oficial de México (INPC del INEGI). En R | [Ver →](https://professionalsarmientojose96-hub.github.io/inflacion_personal/) |
| **[Rastreador de precios](https://github.com/professionalsarmientojose96-hub/Rastreador_precios)** | Sigue los cambios de precio de los componentes de una PC. En R | — |

---

### 🧰 Con qué trabajo

**Lenguajes:** Python · R · SQL · PowerShell · Bash<br>
**Datos:** DuckDB · SQL Server · window functions y CTE · NVD, CISA KEV y FIRST EPSS<br>
**Sistemas:** Windows (Visor de eventos) · Linux (journald, systemd, syslog) · WSL<br>
**Prácticas:** pruebas con pytest · GitHub Actions · GitHub Pages · anonimización de datos · releases LTS

---

### 📫 Contacto

- Correo: **[professional.sarmientojose96@gmail.com](mailto:professional.sarmientojose96@gmail.com)**, también para PADRINO
- LinkedIn: [José Sarmiento Campos](https://www.linkedin.com/in/jos%C3%A9-sarmiento-campos-ab7a271a2)

<sub>Todas mis herramientas son para revisar **tus propios equipos** o los que administras con permiso.</sub>
