# ECG Simulator: simulador de arritmias para enfermería

**Simulador web para aprender a reconocer arritmias en un ECG de 12 derivaciones, con teoría, criterios y autoevaluación en el mismo lugar.**

[![Demo](https://img.shields.io/badge/Probalo-demo_online-10b981)](https://ecg-simulator2.vercel.app)
[![CI](https://github.com/lankamar/ecg-simulator/actions/workflows/ci.yml/badge.svg)](https://github.com/lankamar/ecg-simulator/actions/workflows/ci.yml)
[![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-green.svg)](LICENSE)

<a href="https://ecg-simulator2.vercel.app"><img src="docs/img/simulador-12-derivaciones.webp" alt="Simulador mostrando un ritmo sinusal normal en 12 derivaciones con la tira de ritmo en DII" width="800"/></a>

## El problema

Leer un electrocardiograma se aprende viendo muchos trazados y comparándolos con lo normal. En la formación de enfermería, ese material suele estar repartido entre libros, láminas y apuntes, y casi nunca permite medir sobre el trazado ni compararlo lado a lado con un ritmo sinusal.

## Qué hace

- **29 arritmias**, filtrables entre supraventriculares y ventriculares, con buscador. Incluyen bloqueos y ritmos de la unión.
- **ECG de 12 derivaciones** en tiempo real y **tira de ritmo en DII**, con velocidades de 0,5×, 1× y 2×.
- **Medición sobre el trazado**, horizontal y vertical, también dentro de la lupa y de la tira de ritmo.
- **Modo comparación** con el ritmo sinusal normal, lado a lado.
- Para cada arritmia, pestañas de **teoría, criterios e interpretación** paso a paso, y un **cuestionario**: 90 preguntas en las fichas más 24 en el banco extendido.
- **Seguimiento del progreso**: qué arritmias viste y cuántas respuestas acertaste. Se guarda en el navegador, sin enviar datos a ningún servidor.

Todo el contenido clínico está escrito en la propia aplicación: no necesita conexión con un modelo de IA ni ninguna clave.

## Cómo probarlo

**En línea:** abrí la [demo](https://ecg-simulator2.vercel.app) y elegí una arritmia en la barra lateral.

**En tu computadora**, con Node.js:

```bash
npm install
npm run dev
```

## Historia

El contenido clínico se basó en el libro de electrocardiografía del Licenciado Cuence, con quien se desarrolló esta versión. Este repositorio es una etapa de una línea de trabajo que se fue reconstruyendo por generaciones:

| Generación | Repositorio | Qué aportó |
|---|---|---|
| V0-Beta | [ECG-Simulator-V0-Beta](https://github.com/lankamar/ECG-Simulator-V0-Beta) (archivado) | Primer prototipo con IA y diseño para celular |
| V1 | [ecg-simulator-v1-archive](https://github.com/lankamar/ecg-simulator-v1-archive) (archivado) | Primer simulador educativo |
| **V2** | **ecg-simulator** (este repositorio) | 12 derivaciones, medición, comparación y autoevaluación |
| V3 | [cardiac-ecg-simulator](https://github.com/lankamar/cardiac-ecg-simulator) | Motor en Python con tres capas fisiológicas, hasta Hodgkin y Huxley |

Los prototipos anteriores quedan archivados como registro del proceso de diseño.

## Tecnología

React 19, TypeScript, Vite y Recharts. El generador de ondas está en `services/engine.ts`, y las fichas clínicas y los cuestionarios, en `services/`. Se despliega en Vercel. El CI compila el proyecto y verifica la codificación UTF-8 en cada cambio.

## Estado y límites

- Es un **recurso educativo**: no sirve para diagnóstico ni reemplaza la lectura supervisada de trazados reales.
- Las ondas son sintéticas: representan los criterios de cada ritmo, no registros de pacientes.
- Todavía no fue evaluado formalmente con estudiantes.

## Autoría

Marcelo Omar Lancry Kamycki (LANKAMAR), Hospital de Clínicas «José de San Martín», UBA. Contenido clínico basado en el libro del Lic. Cuence. El desarrollo se hizo con asistencia de IA.

*Investigación de Marcelo, basada en evidencia y a la espera de la revisión de sus pares.*
