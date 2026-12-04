# SafeDiary_Doc

> Repositorio oficial de documentación del proyecto **SafeDiary**, una aplicación móvil para el registro emocional, autorregulación y red de acompañamiento psicológico inter-sesión.

---

## Información del Proyecto

- **Institución:** Universidad Peruana de Ciencias Aplicadas (UPC)
- **Curso:** Aplicaciones para Dispositivos Móviles (1ACC0238) - NRC 4948
- **Startup:** MindCluster
- **Proyecto:** SafeDiary
- **Docente:** Eduardo Martin Reyes Rodriguez
- **Periodo:** 2026-02

---

## Generar el informe en PDF

1. Desde la raíz del repositorio, une los capítulos en un solo archivo:
   ```bash
   python scripts/build_report.py
   ```
   El script genera los archivos Markdown de TB1, AV2 y TB2 con la versión actual de los capítulos y sus saltos de página.
2. Para la entrega final, abre `docs/upc-pre-202620-1acc0238-4948-mindcluster-report-tb2.md` en VS Code y ejecuta **Markdown PDF: Export (pdf)** con la extensión *Markdown PDF*.

---

## Índice General de Contenidos

Haga clic en cualquiera de las secciones para navegar directamente al contenido correspondiente en los documentos:

### Carátula y Control del Informe
- [Portada y Datos del Equipo](docs/00-cover.md)
- [Registro de Versiones del Informe](docs/00-cover.md#registro-de-versiones-del-informe)
- [Project Report Collaboration Insights](docs/00-cover.md#project-report-collaboration-insights)

---

### [Capítulo I: Presentación](docs/10-chap-1.md#capítulo-i-presentación)
- [1.1. Startup Profile](docs/10-chap-1.md#11-startup-profile)
  - [1.1.1. Descripción de la Startup](docs/10-chap-1.md#111-descripción-de-la-startup)
  - [1.1.2. Perfiles de integrantes del equipo](docs/10-chap-1.md#112-perfiles-de-integrantes-del-equipo)
- [1.2. Solution Profile](docs/10-chap-1.md#12-solution-profile)
  - [1.2.1. Antecedentes y problemática](docs/10-chap-1.md#121-antecedentes-y-problemática)
  - [1.2.2. Lean UX Process](docs/10-chap-1.md#122-lean-ux-process)
    - [1.2.2.1. Lean UX Problem Statements](docs/10-chap-1.md#1221-lean-ux-problem-statements)
    - [1.2.2.2. Lean UX Assumptions](docs/10-chap-1.md#1222-lean-ux-assumptions)
    - [1.2.2.3. Lean UX Hypothesis Statements](docs/10-chap-1.md#1223-lean-ux-hypothesis-statements)
    - [1.2.2.4. Lean UX Canvas](docs/10-chap-1.md#1224-lean-ux-canvas)
- [1.3. Segmentos objetivo](docs/10-chap-1.md#13-segmentos-objetivo)
  - [Segmento objetivo 1: Pacientes jóvenes](docs/10-chap-1.md#segmento-objetivo-1-pacientes-jóvenes)
  - [Segmento objetivo 2: Psicólogos profesionales](docs/10-chap-1.md#segmento-objetivo-2-psicólogos-profesionales)

---

### [Capítulo II: Requirements Development and Software Solution Design](docs/20-chap-2.md#capítulo-ii-requirements-development-and-software-solution-design)
- [2.1. Competidores](docs/20-chap-2.md#21-competidores)
  - [2.1.1. Análisis competitivo](docs/20-chap-2.md#211-análisis-competitivo)
  - [2.1.2. Estrategias y tácticas frente a competidores](docs/20-chap-2.md#212-estrategias-y-tácticas-frente-a-competidores)
- [2.2. Entrevistas](docs/20-chap-2.md#22-entrevistas)
  - [2.2.1. Diseño de entrevistas](docs/20-chap-2.md#221-diseño-de-entrevistas)
  - [2.2.2. Registro de entrevistas](docs/20-chap-2.md#222-registro-de-entrevistas)
  - [2.2.3. Análisis de entrevistas](docs/20-chap-2.md#223-análisis-de-entrevistas)
    - [Análisis del segmento objetivo 1: Pacientes jóvenes](docs/20-chap-2.md#análisis-del-segmento-objetivo-1-pacientes-jóvenes)
    - [Análisis del segmento objetivo 2: Psicólogos profesionales](docs/20-chap-2.md#análisis-del-segmento-objetivo-2-psicólogos-profesionales)
- [2.3. Needfinding](docs/20-chap-2.md#23-needfinding)
  - [2.3.1. User Personas](docs/20-chap-2.md#231-user-personas)
  - [2.3.2. User Task Matrix](docs/20-chap-2.md#232-user-task-matrix)
  - [2.3.3. User Journey Mapping](docs/20-chap-2.md#233-user-journey-mapping)
  - [2.3.4. Empathy Mapping](docs/20-chap-2.md#234-empathy-mapping)
  - [2.3.5. Big Picture EventStorming](docs/20-chap-2.md#235-big-picture-eventstorming)
  - [2.3.6. Ubiquitous Language](docs/20-chap-2.md#236-ubiquitous-language)
- [2.4. Requirements specification](docs/20-chap-2.md#24-requirements-specification)
  - [2.4.1. User Stories](docs/20-chap-2.md#241-user-stories)
  - [2.4.2. Impact Mapping](docs/20-chap-2.md#242-impact-mapping)
  - [2.4.3. Product Backlog](docs/20-chap-2.md#243-product-backlog)
- [2.5. Strategic-Level Domain-Driven Design](docs/20-chap-2.md#25-strategic-level-domain-driven-design)
  - [2.5.1. EventStorming](docs/20-chap-2.md#251-eventstorming)
    - [2.5.1.1. Candidate Context Discovery](docs/20-chap-2.md#2511-candidate-context-discovery)
    - [2.5.1.2. Domain Message Flows Modeling](docs/20-chap-2.md#2512-domain-message-flows-modeling)
    - [2.5.1.3. Bounded Context Canvases](docs/20-chap-2.md#2513-bounded-context-canvases)
  - [2.5.2. Context Mapping](docs/20-chap-2.md#252-context-mapping)
  - [2.5.3. Software Architecture](docs/20-chap-2.md#253-software-architecture)
    - [2.5.3.1. Software Architecture Context Level Diagrams](docs/20-chap-2.md#2531-software-architecture-context-level-diagrams)
    - [2.5.3.2. Software Architecture Container Level Diagrams](docs/20-chap-2.md#2532-software-architecture-container-level-diagrams)
    - [2.5.3.3. Software Architecture Deployment Diagrams](docs/20-chap-2.md#2533-software-architecture-deployment-diagrams)
- [2.6. Tactical-Level Domain-Driven Design](docs/20-chap-2.md#26-tactical-level-domain-driven-design)
  - [2.6.1. Bounded Context: IAM](docs/20-chap-2.md#261-bounded-context-iam)
  - [2.6.2. Bounded Context: Profiles](docs/20-chap-2.md#262-bounded-context-profiles)
  - [2.6.3. Bounded Context: AssistantAI](docs/20-chap-2.md#263-bounded-context-assistantai)
  - [2.6.4. Bounded Context: Diary](docs/20-chap-2.md#264-bounded-context-diary)
  - [2.6.5. Bounded Context: DailyCare (Routines)](docs/20-chap-2.md#265-bounded-context-dailycare-routines)
  - [2.6.6. Bounded Context: Professional Care & Scheduling](docs/20-chap-2.md#266-bounded-context-professional-care--scheduling)

---

### [Capítulo III: Solution UI/UX Design](docs/30-chap-3.md#capítulo-iii-solution-uiux-design)
- [3.1. Product design](docs/30-chap-3.md#31-product-design)
  - [3.1.1. Style Guidelines](docs/30-chap-3.md#311-style-guidelines)
    - [3.1.1.1. General Style Guidelines](docs/30-chap-3.md#3111-general-style-guidelines)
  - [3.1.2. Information Architecture](docs/30-chap-3.md#312-information-architecture)
    - [3.1.2.1. Organization Systems](docs/30-chap-3.md#3121-organization-systems)
    - [3.1.2.2. Labelling Systems](docs/30-chap-3.md#3122-labelling-systems)
    - [3.1.2.3. SEO Tags and Meta Tags](docs/30-chap-3.md#3123-seo-tags-and-meta-tags)
    - [3.1.2.4. Searching Systems](docs/30-chap-3.md#3124-searching-systems)
    - [3.1.2.5. Navigation Systems](docs/30-chap-3.md#3125-navigation-systems)
  - [3.1.3. Landing Page UI Design](docs/30-chap-3.md#313-landing-page-ui-design)
    - [3.1.3.1. Landing Page Wireframe](docs/30-chap-3.md#3131-landing-page-wireframe)
    - [3.1.3.2. Landing Page Mock-up](docs/30-chap-3.md#3132-landing-page-mock-up)
  - [3.1.4. Mobile Applications UX/UI Design](docs/30-chap-3.md#314-mobile-applications-uxui-design)
    - [3.1.4.1. Mobile Applications Wireframes](docs/30-chap-3.md#3141-mobile-applications-wireframes)
    - [3.1.4.2. Mobile Applications Wireflow Diagrams](docs/30-chap-3.md#3142-mobile-applications-wireflow-diagrams)
    - [3.1.4.3. Mobile Applications Mock-ups](docs/30-chap-3.md#3143-mobile-applications-mock-ups)
    - [3.1.4.4. Mobile Applications User Flow Diagrams](docs/30-chap-3.md#3144-mobile-applications-user-flow-diagrams)
    - [3.1.4.5. Mobile Applications Prototyping](docs/30-chap-3.md#3145-mobile-applications-prototyping)

---

### [Capítulo IV: Product Implementation & Validation](docs/40-chap-4.md#capítulo-iv-product-implementation--validation)
- [4.1. Software Configuration Management](docs/40-chap-4.md#41-software-configuration-management)
  - [4.1.1. Software Development Environment Configuration](docs/40-chap-4.md#411-software-development-environment-configuration)
  - [4.1.2. Source Code Management](docs/40-chap-4.md#412-source-code-management)
  - [4.1.3. Source Code Style Guide & Conventions](docs/40-chap-4.md#413-source-code-style-guide--conventions)
  - [4.1.4. Software Deployment Configuration](docs/40-chap-4.md#414-software-deployment-configuration)
  - [4.2. Landing Page & Mobile Application Implementation](docs/40-chap-4.md#42-landing-page--mobile-application-implementation)
    - [4.2.1. Sprint 1](docs/40-chap-4.md#421-sprint-1)
    - [4.2.2. Sprint 2 y aplicación profesional Flutter](docs/40-chap-4.md#422-sprint-2)
    - [4.2.3. Sprint 3](docs/40-chap-4.md#423-sprint-3)
  - [4.3. Validation Interviews](docs/40-chap-4.md#43-validation-interviews)
  - [4.4. Video About-the-Product](docs/40-chap-4.md#44-video-about-the-product)
  - [4.5. Video About-the-Team](docs/40-chap-4.md#45-video-about-the-team)

---

### Secciones Finales
- [Conclusiones](docs/80-conclusions.md)
- [Recomendaciones](docs/81-recommendations.md)
- [Bibliografía](docs/90-bibliography.md)
- [Anexos](docs/99-annexes.md)

