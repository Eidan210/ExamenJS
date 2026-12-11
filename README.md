<div align="center">

<a href="https://eidan210.github.io/portafolio-junior/">
  <img src="docs/assets/banner.svg" alt="ACME School" width="100%"/>
</a>

<br/>

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-4338CA?style=for-the-badge&logo=javascript&logoColor=white)
![Web Components](https://img.shields.io/badge/Web_Components-Shadow_DOM-4338CA?style=for-the-badge&logo=webcomponentsdotorg&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-4338CA?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-4338CA?style=for-the-badge&logo=css&logoColor=white)
![localStorage](https://img.shields.io/badge/persistencia-localStorage-4338CA?style=for-the-badge)
![Node.js](https://img.shields.io/badge/tests-Node.js_assert-4338CA?style=for-the-badge&logo=nodedotjs&logoColor=white)

**Crea exámenes y resuélvelos con cuenta atrás.**<br/>
Calificación automática e informe de estadísticas con su prueba unitaria.

[El problema](#el-problema) ·
[Tecnologías](#tecnologías) ·
[Funciones clave](#funciones-clave) ·
[Evidencias](#evidencias) ·
[Instalación y uso](#instalación-y-uso) ·
[Aprendizajes](#aprendizajes)

</div>

---

## Sobre el proyecto

Aplicación web en **JavaScript puro**, sin frameworks, para **crear exámenes** y **resolverlos con cuenta atrás**. Tiene inicio de sesión, gestión de usuarios y calificación automática con desglose de respuestas.

Esta es la **versión más completa**: parte de la versión documentada ([`examen`](https://github.com/Eidan210/examen)) y añade un **informe de estadísticas por examen** con su **prueba unitaria** en Node.js. El historial de desarrollo original está en [`ProyectoJavaScript`](https://github.com/Eidan210/ProyectoJavaScript).

![Examen en curso con temporizador](docs/realizar-examen.webp)

<img src="docs/assets/flow.svg" alt="Login, crear, resolver, calificar e informe" width="100%"/>

## El problema

Evaluar con formularios sueltos no permite controlar cuánto tiempo tiene el estudiante, quién accede ni cómo se califica. Un colegio (ACME School) necesita que los docentes armen sus exámenes, que los estudiantes los presenten con un tiempo límite y que la nota se calcule sola contra un porcentaje mínimo de aprobación.

## Tecnologías

| Tecnología | Para qué se usa |
| :--- | :--- |
| **JavaScript (ES6+)** | Clases (`ExamenStorage`, `GestorExamenes`), módulos ES, temporizador con `setInterval` y render dinámico. |
| **Web Components** | `<login-acme>` y `<resolver-examen>` encapsulan su vista y su lógica en Shadow DOM. |
| **localStorage** | Persistencia de usuarios, sesión, exámenes (`examenes_data`), examen en curso y resultados. |
| **HTML5 y CSS3** | Cuatro pantallas: login, portal de creación, lista de exámenes y resolución. |
| **Node.js (`assert`)** | Prueba unitaria del cálculo de estadísticas, sin dependencias. |

## Funciones clave

<img src="docs/assets/features.svg" alt="Usuarios, creación, resolución con cuenta atrás y estadísticas" width="100%"/>

<details>
<summary><b>Ver todas las funciones</b></summary>

- **Login y registro** en un Web Component. La primera vez se crea un administrador por defecto. Los nuevos registros entran como *Estudiante* y no se permiten correos repetidos.
- **Portal de creación:** crear, editar y eliminar exámenes con código, título, tiempo, porcentaje de aprobación, descripción y preguntas dinámicas. Cada pregunta admite varias respuestas y exactamente una correcta, y se valida todo antes de guardar.
- **Gestión de usuarios:** lista con los resultados de cada uno, cambio de correo y de rol (Estudiante, Profesor, Administrativo).
- **Lista de exámenes** con buscador por título y vista previa en la que el estudiante registra su identificación y nombre.
- **Resolución con cuenta atrás:**
  - el reloj se pone en rojo en el último minuto;
  - el tiempo se calcula desde la hora de inicio, así que recargar la página no lo reinicia;
  - al llegar a cero el examen se envía solo.
- **Calificación automática:** porcentaje obtenido, aprobado o reprobado frente al mínimo, desglose pregunta por pregunta con la respuesta correcta y registro del resultado.
- **Informe de estadísticas** por examen: estudiantes que lo presentaron, promedio de porcentajes, aprobados y porcentaje de aprobados. El cálculo vive en una función pura (`estadisticas.js`) que sirve igual en el navegador y en Node.

</details>

## Evidencias

| Inicio de sesión | Portal de creación | Lista de exámenes |
| :---: | :---: | :---: |
| ![Login](docs/login.webp) | ![Portal de creación de exámenes](docs/portal-creacion.webp) | ![Lista de exámenes disponibles](docs/lista-examenes.webp) |

| Resultado con desglose |
| :---: |
| ![Resultado del examen](docs/resultado.webp) |

> Capturas tomadas con exámenes y estudiantes de ejemplo cargados en `localStorage`.

Prueba unitaria del informe de estadísticas:

```text
$ node ProyectoJavaScript/tests/estadisticas.test.js
Pruebas de estadísticas OK
```

```mermaid
flowchart LR
    L["login oc/<br/>&lt;login-acme&gt;"] -->|"sesión"| P["PortalCreaciónExamen/<br/>crear · editar · usuarios · estadísticas"]
    P -->|"examenes_data"| E["Examenes.html<br/>lista + buscador"]
    E --> V["PreviewExamen.html<br/>datos del estudiante"]
    V -->|"examen_actual"| R["RealizarExamen.html<br/>&lt;resolver-examen&gt; + temporizador"]
    R -->|"resultados_examenes"| P
```

## Instalación y uso

No necesita instalación ni dependencias:

```bash
git clone https://github.com/Eidan210/ExamenJS.git
cd ExamenJS
```

1. Abre [`ProyectoJavaScript/Proyecto JavaScript/login oc/index.html`](ProyectoJavaScript/Proyecto%20JavaScript/login%20oc/index.html) con **Live Server** (los módulos ES no cargan desde `file://`). Otra opción es `python -m http.server` en la raíz del repositorio.
2. Entra con el administrador por defecto: `admin@acme.edu` / `admin123`. También puedes registrarte como estudiante.
3. Crea un examen en el portal y resuélvelo desde **Resolver examen**.

Para ejecutar la prueba unitaria (requiere Node.js):

```bash
node ProyectoJavaScript/tests/estadisticas.test.js
```

```text
ProyectoJavaScript/Proyecto JavaScript/
├── login oc/                 # Login y registro (<login-acme>)
├── PortalCreaciónExamen/     # CrearExamen.html, app.js, styles.css
│                             #   + estadisticas.js (informe; navegador y Node)
└── ResolverExamen-contador/  # Lista, vista previa y resolución (<resolver-examen>)
```

## Aprendizajes

- **Cómo funciona lo que los frameworks esconden:** estado, render dinámico y navegación entre vistas solo con JavaScript.
- **Encapsular componentes** con Custom Elements y Shadow DOM, clonando un `<template>` del HTML.
- **Temporizadores robustos:** `setInterval` con su limpieza y un cálculo del tiempo restante que no se reinicia al recargar.
- **Modelar datos y pasarlos entre páginas** con `localStorage`: exámenes, examen en curso y resultados.
- **Validar antes de guardar:** campos obligatorios, tiempo positivo y una respuesta correcta por pregunta.
- **Separar la lógica para poder probarla:** el cálculo de estadísticas es una función pura con un envoltorio UMD (`module.exports` en Node, `window` en el navegador), y por eso se puede verificar con `assert` sin abrir el navegador.
- **Límite conocido:** las contraseñas se guardan en texto plano en `localStorage` porque no hay backend. Es aceptable para practicar, no para producción.

<div align="center">
<br/>
<sub>Desarrollado por <b>Eidan Alexander Carreño</b> (<a href="https://github.com/Eidan210">@Eidan210</a>) · Campuslands · <a href="https://eidan210.github.io/portafolio-junior/">Ver mi portafolio</a></sub>
</div>
