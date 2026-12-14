<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/EN-English-1f6feb?style=for-the-badge"></a>
  <a href="README.es.md"><img alt="Español" src="https://img.shields.io/badge/ES-Espa%C3%B1ol-d29922?style=for-the-badge"></a>
</p>

<p align="center">
  <img src="assets/profile.png" width="140" alt="Cristian Benegas" />
</p>

<h1 align="center">Cristian Benegas</h1>
<h3 align="center">Ingeniero de Software Backend</h3>

<p align="center">
  Córdoba, Argentina · Remoto<br/>
  Diseño plataformas con gran volumen de datos y convierto dominios complejos en sistemas mantenibles.<br/>
  Actualmente desarrollo <a href="https://calcugas.com"><b>CalcuGas</b></a>, un SaaS para el cálculo de instalaciones de gas según la norma NAG-200.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/cristianbenegas-developer/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:benegascristian@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/cbenegas"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://calcugas.com"><img src="https://img.shields.io/badge/CalcuGas-FFB000?style=for-the-badge&logoColor=black" alt="CalcuGas"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white" alt="OpenSearch">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
</p>

---

## Proyectos destacados

> **Código fuente:** CalcuGas, BeneGAS y WorkNotes son productos propietarios. El código es privado por razones de confidencialidad y seguridad. Con gusto puedo explicar la arquitectura o recorrer el código en una conversación.

### CalcuGas — SaaS de instalaciones de gas NAG-200

**CalcuGas** es un SaaS full-stack para el diseño y cálculo de instalaciones de gas natural bajo la norma NAG-200 de Argentina. Un editor visual basado en grafos modela la instalación; el motor calcula el diámetro de cada tramo, valida la caída de presión y genera la documentación reglamentaria y la lista de materiales. Construido íntegramente en Next.js con Prisma y Turso.

`Next.js` · `TypeScript` · `Prisma` · `Turso` · `NextAuth`

<p align="center">
  <a href="https://calcugas.com"><img src="assets/calcugas-hero.gif" width="100%" alt="Demo de CalcuGas: diagrama, cálculo automático NAG-200 y lista de materiales"></a>
</p>

**En vivo:** [calcugas.com](https://calcugas.com) · [Tutorial de 4 minutos](https://calcugas.com/#tutorial) · [Resumen de 1 minuto](assets/videos/calcugas-presentation.mp4)

<table>
  <tr>
    <td width="50%"><img src="assets/calcugas-editor.webp" alt="Editor de grafos de CalcuGas con cálculo automático NAG-200"></td>
    <td width="50%"><img src="assets/calcugas-results.webp" alt="Lista de materiales de CalcuGas agrupada por diámetro"></td>
  </tr>
  <tr>
    <td align="center"><sub>Editor basado en grafos con cálculo automático NAG-200</sub></td>
    <td align="center"><sub>Lista de materiales agrupada por diámetro</sub></td>
  </tr>
</table>

### BeneGAS — Calculadora de escritorio para instalaciones de gas

**BeneGAS** es la aplicación de escritorio que inició la línea: una app Windows en C# para el diseño de instalaciones de gas según NAG-200, en producción durante más de cinco años. Introdujo el editor basado en grafos, el cálculo automático de diámetros y la documentación en Excel que luego CalcuGas llevó a la web.

`C#` · `Windows` · `NAG-200`

<table>
  <tr>
    <td width="50%"><img src="assets/benegas-tolerance.webp" alt="Validación de tolerancia de BeneGAS con diámetro sugerido"></td>
    <td width="50%"><img src="assets/benegas-editor.webp" alt="Editor de cañerías basado en grafos de BeneGAS"></td>
  </tr>
  <tr>
    <td align="center"><sub>Validación automática de tolerancia con diámetro sugerido</sub></td>
    <td align="center"><sub>Editor de cañerías con paleta de materiales</sub></td>
  </tr>
</table>

### WorkNotes — Gestión de trabajos para profesionales independientes

**WorkNotes** es una aplicación web para profesionales independientes: clientes, proyectos, tareas, registro de horas, facturación y notas en un solo lugar. Pensada para reemplazar planillas y procesos en papel.

`Next.js` · `Firebase`

<table>
  <tr>
    <td width="50%"><img src="assets/worknotes-clients.webp" alt="Lista de clientes de WorkNotes con estado de deuda y al día"></td>
    <td width="50%"><img src="assets/worknotes-config.webp" alt="Configuración de categorías y etiquetas de WorkNotes"></td>
  </tr>
  <tr>
    <td align="center"><sub>Clientes con estado de deuda/al día automático</sub></td>
    <td align="center"><sub>Categorías y etiquetas configurables</sub></td>
  </tr>
</table>

### MiniRAG — Un pipeline RAG desde cero

Sistema RAG construido desde cero para entender cada capa: chunking de documentos, embeddings, búsqueda híbrida en OpenSearch, reranking y generación de respuestas con LLM.

`Python` · `OpenSearch` · `SentenceTransformers` · `OpenAI API`

---

## En qué me enfoco

- **Arquitectura backend** para plataformas con gran volumen de datos e integraciones distribuidas.
- **Procesamiento de eventos y observabilidad** — monitoreo, alertas y correlación de fallas a escala de telecomunicaciones.
- **Modelado de dominios complejos** — convertir reglas regulatorias y conocimiento operativo en software.
- **IA aplicada** — sistemas RAG, tool calling, evaluaciones y guardrails.

---

## Contacto

Siempre estoy abierto a hablar de arquitectura backend, plataformas de datos e IA aplicada. Disponible para roles de backend/platform engineering y colaboraciones de producto.

[LinkedIn](https://www.linkedin.com/in/cristianbenegas-developer/) · [Email](mailto:benegascristian@gmail.com) · [GitHub](https://github.com/cbenegas?tab=repositories) · [CalcuGas](https://calcugas.com)

<p align="center"><sub>Gracias por pasar.</sub></p>
