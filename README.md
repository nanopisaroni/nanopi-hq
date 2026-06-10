# Nanopi HQ

**Una central de operaciones autónoma impulsada por IA.**

Esto no es un chatbot. Es un agente de IA que vive en un servidor, ejecuta tareas autónomas, se comunica por múltiples canales, y orquesta un ecosistema completo de proyectos, automatizaciones y subagentes.

La página [`index.html`](index.html) explica el sistema completo.

## Filosofía

- **Un agente, no un asistente.** No es un chatbot al que le hablás y te responde. Es un agente autónomo que vive en tu servidor, tiene acceso a tus archivos, ejecuta código, navega la web, programa tareas, y puede actuar en tu nombre.

- **Canales separados por propósito.** No todo en una misma conversación. Cada tipo de interacción tiene su canal: DM para pedir cosas, un grupo técnico para reportes automáticos, kanban para tareas complejas, canales específicos por proyecto.

- **Skills como memoria procedural.** Cada capacidad está encapsulada en un skill — un archivo Markdown con instrucciones, triggers, pitfalls y scripts. El agente carga skills según la tarea.

- **Aprendizaje continuo.** Con cada interacción, el agente registra lo aprendido. Si descubre un approach nuevo, lo guarda como skill. Si un skill está desactualizado, lo parchea solo.

## Stack

| Componente | Opción |
|---|---|
| **Agente** | [Hermes Agent](https://hermes-agent.nousresearch.com) (open source) |
| **Modelo principal** | DeepSeek V4 Flash |
| **Modelo de visión** | Gemini 2.5 Flash |
| **Canales** | Telegram + WhatsApp |
| **Infraestructura** | VM local + Vercel |
| **Costo operativo** | ~$3/semana (~$0.0014/día el brief matutino) |

## Proyectos construidos con el agente

Todos deployados y mantenidos por el agente:

| Proyecto | Descripción |
|---|---|
| **RIGI Tracker** | Seguimiento de inversiones bajo el RIGI en Argentina |
| **Punto de Partida** | Comparador de indicadores Argentina vs. benchmark global |
| **¿A Quién Criticás?** | Archivo interactivo de crítica política argentina (25 perfiles) |
| **Panteón Personal** | Libro digital + audiolibro sobre 16 pensadores de referencia |
| **Nuestra PBP** | Catálogo digital de biblioteca popular con estante 3D |
| **Ausencia del Estado** | Investigación con consultas de acceso a la información pública |
| **Portfolio Tracker** | Google Sheet con KPIs trimestrales de +20 startups |
| **La Oveja Industrial** | Sitio web + lead generation para PyME de pintura industrial |

## Cómo explorar

1. Abrí [`index.html`](index.html) en un navegador para ver la explicación visual
2. Revisá la sección de skills para entender el sistema de módulos
3. La sección de arquitectura de canales explica la estructura organizativa

---

*Hecho con [Hermes Agent](https://hermes-agent.nousresearch.com) por [Leandro Pisaroni](https://nanopisaroni.vercel.app)*
