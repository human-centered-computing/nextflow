[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextFlow

[Flujo de trabajo y criterios de aceptación (inglés)](docs/WORKFLOW.md)

> Este repositorio público de documentación se basa en la especificación del Framework. La implementación, la publicación y la preparación operativa requieren una revisión por separado. Se conservan el material y el historial originales del Framework.
>
> [Especificación original](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextFlow/README.md) · [Planificación y análisis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextFlow)

> **Estándar de localización:** El inglés es el idioma canónico, predeterminado y de respaldo. El selector ofrece las ocho versiones de la documentación. [Política de HCC](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Dependencias del repositorio y del módulo

- **Repositorio de producto independiente:** [NextFlow](https://github.com/human-centered-computing/nextflow)
- [Catálogo de repositorios del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Módulos y repositorios relacionados (referencias de diseño, no pruebas de integración en funcionamiento):**

- [NextApproval](https://github.com/human-centered-computing/nextapproval) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextApproval/README.md)
- [NextTask](https://github.com/human-centered-computing/nexttask) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.md)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.md)

## Propósito

Espacio de NextLife para procesos configurables, orquestación y ejecución de flujos de trabajo.

## Diseño y criterios de aceptación (propuesta)

Define desencadenantes, transiciones de estado, recuperación de errores, decisiones humanas y eventos de auditoría. Separa las definiciones de flujo de la autoridad para asignar tareas y aprobar.

## Arquitectura

La configuración, las interfaces y las integraciones específicas de esta aplicación se mantienen aquí. Los componentes compartidos de código abierto de Core deben conservar su versionado independiente y referenciarse mediante el [catálogo central de Core](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) en lugar de copiarse en este módulo.

## Trabajo existente

El repositorio personal NextLife contiene un [espacio de trabajo existente para la aplicación NextFlow](https://github.com/muratdelen/NextLife/tree/main/apps/NextFlow). Sirve de referencia para una evaluación y migración posteriores; **su código fuente y configuración no se han copiado aquí**. Revisa las dependencias, licencias, privacidad y secretos antes de cualquier migración.

**Estado:** Solo estructura documental; este repositorio aún no contiene la implementación migrada de la aplicación.
