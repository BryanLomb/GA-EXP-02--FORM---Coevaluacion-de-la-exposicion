# GA-EXP-02 — Informe de coevaluación de exposiciones

ISR-701 Aplicaciones Distribuidas — UTEQ — SPA 2026-2027

Informe en LaTeX con una sección por equipo observado. Cada sección contiene
identificación, nivel 0–4 y evidencia por dimensión (D1–D6), nota sugerida con
su cuenta, una fortaleza y una mejora accionables.

## Requisitos

- TeX Live con `pdflatex` (probado con pdfTeX / TeX Live 2026 en Arch Linux)
- Paquetes: `babel-spanish`, `geometry`, `xcolor`,
  `tabularx`, `array`, `ragged2e`, `amsmath`, `xurl`, `hyperref`

En Arch/Omarchy:

    sudo pacman -S texlive-basic texlive-latex texlive-latexextra texlive-langspanish

## Compilación

Desde la raíz del repositorio (`latexmk` no es obligatorio):

    pdflatex informe.tex
    pdflatex informe.tex

Se compila **dos veces** para resolver el índice y las referencias internas.
El resultado es `informe.pdf`, que está versionado en el repositorio.

Limpieza de auxiliares:

    rm -f *.aux *.log *.out *.toc *.fls *.fdb_latexmk

## Estructura

    .
    ├── README.md
    ├── informe.tex            # documento principal (preámbulo y carátula)
    ├── secciones/             # una sección por equipo observado
    │   └── eq-lmrt.tex
    ├── hojas_campo/           # foto de la hoja de campo de cada equipo (P5)
    │   └── eq-lmrt-hoja-01.jpg
    └── .gitignore

## Checklist antes del commit

- [ ] P1: PDF de una página en el SGA con carátula y URL del repo en una sola línea (se sube aparte, no vive en este repo)
- [ ] P2: `informe.pdf` se regenera compilando `informe.tex` con las instrucciones de arriba
- [ ] P3: commit antes de las 23:59 del día de la sesión
- [ ] P4: evidencia propia, observada y verificable; sin IA ni datos inventados
- [ ] P5: `hojas_campo/` con la foto de cada equipo evaluado
- [ ] P6: ninguna dimensión sin evidencia (3 o más = CERO)
- [ ] I1: todos los bloques completos en todas las secciones
- [ ] I2: cada nivel respaldado por una observación concreta (diapositiva, minuto, error, salida de demo, pregunta/respuesta)
- [ ] I3: el nivel coincide con la evidencia (sin saltos de 2+ niveles injustificados)
- [ ] I4: fórmula y aritmética correctas, con la cuenta escrita
- [ ] I5: fortaleza y mejora específicas y accionables
