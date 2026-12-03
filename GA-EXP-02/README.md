# GA-EXP-02 — Informes de Coevaluación de Exposiciones (ISR-401)

Esta carpeta contiene los informes individuales de evaluación de pares correspondientes a la actividad **GA-EXP-02** (coevaluación de las exposiciones de compañeros en Ingeniería de Requerimientos, SPA 2026–2027), redactados en **LaTeX** conforme a las normas de entrega de la asignatura.

## Estructura de la carpeta

- `coevaluacion_equipo1.tex` / `coevaluacion_equipo1.pdf`: Coevaluación del equipo de *Sistema de Gestión de Restaurante con IA* (Danela Arteaga, Luis Paca y Roselyn Sánchez).
- `coevaluacion_equipo2.tex` / `coevaluacion_equipo2.pdf`: Coevaluación del equipo *PFC SGMC — Caja de Ahorros 7 Colinas* (Claude + Taiga).
- `coevaluacion_equipo3.tex` / `coevaluacion_equipo3.pdf`: Coevaluación del equipo *CNRV — NEXORA* (Jira + ChatGPT).
- `README.md`: Documentación de compilación y contenido de la carpeta.

> Nota: Cada informe corresponde a un equipo distinto al propio y se mantiene dentro de la extensión indicada (1 a 2 páginas por equipo evaluado).

## Requisitos y compilación en LaTeX

- **Compilador:** `pdflatex` (distribución TeX Live / MiKTeX con soporte para español).
- **Dependencias / paquetes utilizados:** `inputenc`, `babel` (`spanish`), `geometry`, `array`, `booktabs`.

Para compilar cada documento y regenerar su PDF desde la línea de comandos:

```bash
pdflatex coevaluacion_equipo1.tex
pdflatex coevaluacion_equipo1.tex

pdflatex coevaluacion_equipo2.tex
pdflatex coevaluacion_equipo2.tex

pdflatex coevaluacion_equipo3.tex
pdflatex coevaluacion_equipo3.tex