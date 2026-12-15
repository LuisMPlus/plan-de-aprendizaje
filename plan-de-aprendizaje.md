# Mi plan de aprendizaje · 8 semanas

## Diagnóstico
- **Lo que ya sé hacer (con evidencia):**
  - Desarrollar APIs REST en Node.js, Express y TypeScript estricto con arquitectura modular por capas, validación de entrada y documentación OpenAPI/Scalar (evidencia: módulo de productos `GET /productos`, diseño en `docs/api-pedidos.md` e integración de `GET /api/docs` en el repo de Feria Andina).
  - Construir interfaces en React + TypeScript + Redux Toolkit con tests automatizados en Vitest, Supertest y Testing Library (evidencia: módulo de catálogo y componente `TarjetaProducto` en Feria Andina).
  - Modelar diagramas de dominio y clases usando Mermaid y Draw.io (evidencia: trabajos prácticos de la universidad) y comprender la teoría del perfil WAE (Conallen) y los fundamentos de parsing de HTML/DOM.
- **Lo que me falta para Fullstack (orientado a herramientas de análisis web):**
  - Dominar crawling y scraping en el ecosistema Node.js + TypeScript (recorrido recursivo de enlaces con control de profundidad, prevención de ciclos, límites de dominio y manejo de HTML estático vs. páginas renderizadas con JS).
  - Traducir datos estructurados extraídos del DOM a una generación automática y válida de diagramas de clases con estereotipos del perfil WAE/Conallen en sintaxis Mermaid.
  - Conectar un proceso largo del backend (crawling) con una interfaz web en React que renderice el diagrama resultante de forma clara e interactiva.

## Objetivos
1. **En 4 semanas**, construir en Node.js + TypeScript un motor de crawling y scraping que recorra un sitio web (hasta profundidad configurable dentro del mismo dominio), extraiga sus páginas, formularios y enlaces, y genere automáticamente un archivo Mermaid (`.mmd`) con estereotipos del perfil WAE/Conallen (`«Client Page»`, `«Server Page»`, `«Form»`).
   - **Evidencia:** repositorio público en GitHub con el servicio + CLI funcionando, tests unitarios en verde con Vitest y el archivo `.mmd` generado al analizar el sitio local de Feria Andina.
2. **En 6 semanas** (semanas 4 a 6), exponer el crawler mediante una API en Express y construir una interfaz web en React + TypeScript que permita ingresar una URL, visualizar el listado de rutas descubiertas y renderizar el diagrama WAE automáticamente en pantalla.
   - **Evidencia:** release `v1.0.0` en el mismo repositorio con frontend y backend integrados, capturas del diagrama renderizado en el `README.md` y pasos de instalación probados en limpio.

## Recursos (verificados)
| Recurso | Link | Lo propuso | Verificado |
|---|---|---|---|
| Node.js · Documentación oficial (API `fetch`, `URL`, `fs`) | https://nodejs.org/docs/latest/api/ | IA | [ ] Pendiente de abrir |
| Cheerio · Documentación oficial (parsing de HTML/DOM en Node) | https://cheerio.js.org/docs/intro | IA | [ ] Pendiente de abrir |
| Mermaid · Sintaxis oficial de Class Diagrams (estereotipos y relaciones) | https://mermaid.js.org/syntax/classDiagram.html | IA | [ ] Pendiente de abrir |
| Playwright · Documentación oficial (solo como referencia si el sitio es SPA con JS) | https://playwright.dev/docs/intro | IA | [ ] Pendiente de abrir |
| OMG · Especificación oficial de UML (base para estereotipos y perfiles) | https://www.omg.org/spec/UML/ | IA | [ ] Pendiente de abrir |

- **Descartados al verificar:**
    - Descartó Playwright porque la v1 alcanza con Cheerio sobre html estatico.

## Proyecto de práctica
**MapaWeb WAE · Analizador visual de sitios web**

Herramienta personal Fullstack (Node.js + Express + TypeScript en el backend; React + TypeScript en el frontend) para evitar perderse al explorar sitios con muchas páginas:
- **Semanas 1–2:** Crawler base en Node + TS con `fetch` nativo y `Cheerio` (cola de URLs visitadas, límite de profundidad y filtro al mismo dominio).
- **Semanas 3–4:** Extractor de estructura (enlaces, formularios, títulos) y generador automático de código Mermaid aplicando estereotipos del perfil WAE/Conallen. Prueba real corriendo el analizador contra el proyecto **Feria Andina** y validando la diagramación con Antigravity.
- **Semanas 5–6:** Endpoint en Express (`POST /api/analizar`) y vista en React que recibe una URL, muestra el árbol de rutas y renderiza el diagrama Mermaid en pantalla.

## Hábitos
- **Bloques fijos:** lunes, miércoles y viernes, 2 horas por día (6 horas semanales) agendadas en el calendario.
- **Límite de foco:** máximo 2 objetivos abiertos durante las 8 semanas; cualquier idea extra pasa directo a la lista de espera.
- **Revisión:** cada viernes, los últimos 15 minutos del bloque, reviso commits de la semana, avance respecto al hito quincenal y si el código tiene tests en verde.
- **Si me atraso una semana:** no agrego horas extra ni salto a tareas de la lista de espera; recorto el alcance de la funcionalidad secundaria de esa semana (por ejemplo, limitar el diagrama WAE solo a páginas y enlaces, dejando formularios para después) para proteger el entregable principal de la semana 5 y la semana 8.

## Lista de espera
- **Aplicación de escritorio nativa (Electron o Tauri):** postergada porque empaquetar el runtime de escritorio suma complejidad de configuración sin resolver el núcleo del crawler ni del diagrama; una vez que la web app funcione en Express + React, envolverla en escritorio es mucho más directo.
- **Descargador completo de sitios estáticos offline (HTML + CSS + assets):** queda afuera del MVP para no mezclar gestión de sistema de archivos y reescritura de rutas con el motor de diagramación.
- **Scraping avanzado de texto con selectores personalizados y soporte de sitios con login:** requiere manejo de sesiones y navegador headless completo; se evaluará recién después de la v1.0.