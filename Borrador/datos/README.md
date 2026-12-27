# DentiTech — TA-PFC-02 (Entrega 2)

**Proyecto:** Sistema de Gestión para Clínica Odontológica Medicus (Cooperativa Jet, Quevedo, Los Ríos)  
**Asignatura:** Ingeniería de Requerimientos (ISR-401) — 4.° Nivel, Paralelo A  
**Docente:** Gleiston Cicerón Guerrero Ulloa, PhD  
**Institución:** Universidad Técnica Estatal de Quevedo (UTEQ) — Facultad de Ciencias de la Computación  
**Cierre de entrega:** 26 de diciembre de 2026, 23:59  
**Repositorio:** https://github.com/kcontrerasc3-cloud/DentiTech

## Integrantes del equipo

- Contreras Chávez Kevin Germán
- Fuertes Calvo Landy Lorena
- Morán Pilaguano Frixon Fernando

## Contenido de la entrega

Esta entrega (`TA-PFC-02`) documenta el análisis, priorización y modelado de requisitos para **DentiTech** bajo ISO/IEC/IEEE 29148:2018, MoSCoW y UML:

- Cierre de correcciones de la Entrega 1 (`C-01` a `C-08`).
- Registro de 8 entrevistas codificadas (`MED-ODO-01` a `MED-ODO-03` y `EXT-PAC-01` a `EXT-PAC-05`).
- 18 requisitos funcionales candidatos (`RF-01` a `RF-18`) y 3 requisitos no funcionales clave (`RNF-01` a `RNF-03`).
- Análisis de conflictos, dependencias y completitud.
- Priorización MoSCoW (incluyendo exclusión `EXC-01`).
- 6 casos de uso UML (`CU-01` a `CU-06`) y diagrama general.
- Matriz de trazabilidad y manifiesto de evidencias con SHA-256.
- Declaración de uso de inteligencia artificial.[cite: 7, 8]

## Estructura esperada

```text
TA-PFC-02/
├── evidencias/
│   ├── MANIFIESTO.md
│   └── TRAZABILIDAD.md
├── figuras/
│   └── casos_uso_general.png
├── main.tex
├── main.pdf
├── referencias.bib
└── README.md
```[cite: 7, 8]

## Requisitos para compilar

- Distribución LaTeX con `pdflatex` y `bibtex` (TeX Live, MiKTeX o MacTeX), o compilación en **Overleaf**.
- Paquetes utilizados en `main.tex`: `inputenc`, `fontenc`, `babel` (español), `geometry`, `graphicx`, `booktabs`, `tabularx`, `longtable`, `array`, `float`, `enumitem`, `microtype`, `adjustbox` y `hyperref`.[cite: 7]

## Instrucciones de compilación

Desde una terminal ubicada en la carpeta de `main.tex`:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
