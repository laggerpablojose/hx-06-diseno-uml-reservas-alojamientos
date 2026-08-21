# HX-06 — Diseño UML para sistema de reservas de alojamientos

## Contexto académico

Este repositorio conserva una evidencia académica de la materia **Diseño de Sistemas de Información**. El trabajo corresponde a un modelo UML elaborado en diagrams.net / draw.io por el **Grupo 27**, a partir de una consigna de sistema de reservas de alojamientos tipo Airbnb.

El objetivo de esta publicación no es presentar una aplicación implementada, sino dejar registro de una práctica académica de análisis y diseño de sistemas.

## Objetivo del trabajo

Representar, mediante diagramas UML, una propuesta de análisis y diseño para un sistema de publicación y reserva de alojamientos. El modelo trabaja con conceptos como usuarios, alojamientos, reservas, fechas disponibles, imágenes, etiquetas, reseñas y tipos de edificio.

## Contenido del archivo draw.io

El archivo principal se conserva en:

```text
./diagramas/original/TP Integrador - Parte 2.drawio
```

También se incluyen exportaciones visuales en PNG para facilitar la consulta desde GitHub:

```text
./docs/exportaciones/00-pagina-1-exportada.png
./docs/exportaciones/01-clases-analisis-g27.png
./docs/exportaciones/02-clases-diseno-g27-spring.png
./docs/exportaciones/03-secuencia-publicar-alojamiento.png
./docs/exportaciones/04-secuencia-reservar-inmueble.png
./docs/exportaciones/hx-06-diagramas-uml.pdf
```

Las páginas principales exportadas son:

- Clases de análisis G27.
- Clases de diseño G27, con separación conceptual por capas.
- Secuencia del caso de uso Publicar Alojamiento.
- Secuencia del caso de uso Reservar Inmueble.
- Una página adicional conservada desde el archivo original.

## Conceptos demostrados

- Modelado UML académico.
- Diagrama de clases de análisis.
- Diagrama de clases de diseño.
- Diagramas de secuencia.
- Separación conceptual en Controller, Service, DAO y Value Object.
- Identificación de entidades del dominio.
- Relaciones, multiplicidades y responsabilidades básicas.
- Derivación de un modelo de diseño desde una consigna funcional.

## Limitaciones

- Es un modelo académico, no una implementación ejecutable.
- No contiene código fuente ni pruebas automatizadas.
- El uso de Spring es conceptual y aparece como criterio de diseño, no como una aplicación Spring desarrollada.
- Puede contener inconsistencias menores de nombres, tipeo, multiplicidades o simplificaciones propias de una entrega académica.
- No debe interpretarse como arquitectura productiva ni como sistema backend completo.

## Cómo visualizar el trabajo

Opción recomendada:

1. Abrir el archivo `.drawio` en [diagrams.net](https://app.diagrams.net/) o en la extensión Draw.io Integration de VS Code.
2. Revisar las páginas del diagrama desde el panel inferior o lateral de la herramienta.

Opción rápida desde GitHub:

1. Abrir las imágenes PNG en `docs/exportaciones/`.
2. Consultar el PDF `docs/exportaciones/hx-06-diagramas-uml.pdf` para ver todas las exportaciones juntas.

## Nota de autenticidad

Este repositorio forma parte del proyecto **El Simposio de Hixon**, orientado a reconstruir y documentar una trayectoria académica real en Tecnología de la Información.

El activo se publica como evidencia histórica de práctica UML. No se presenta como aplicación profesional, API implementada ni sistema productivo.
