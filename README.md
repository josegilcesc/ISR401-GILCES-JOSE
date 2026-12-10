# ISR401 — Ingeniería de Requerimientos

Repositorio académico individual para el desarrollo, control de versiones y entrega de actividades formativas, sumativas y artefactos de la asignatura **Ingeniería de Requerimientos (ISR-401)**, correspondiente a la carrera de Ingeniería de Software de la Universidad Técnica Estatal de Quevedo (UTEQ).

---

## Datos Informativos

- **Institución:** Universidad Técnica Estatal de Quevedo (UTEQ)
- **Facultad:** Facultad de Ciencias de la Computación
- **Carrera:** Ingeniería de Software (Rediseño)
- **Asignatura:** Ingeniería de Requerimientos (ISR-401)
- **Nivel / Paralelo:** 4.º Nivel — Paralelo «B»
- **Periodo Académico:** Segundo Periodo Académico Ordinario (SPA) 2026–2027
- **Docente:** Prof. Gleiston Cicerón Guerrero Ulloa, PhD (`gguerrero@uteq.edu.ec`)
- **Estudiante:** José Ignacio Gilces Carranza
- **URL del Repositorio:** https://github.com/josegilcesc/ISR401-GILCES-JOSE

---

## Estructura del Repositorio

Cada actividad entregada se ubica en su carpeta correspondiente respetando las rutas exigidas por cada guía de evaluación y por el encuadre de la asignatura:

```text
ISR401-GILCES-JOSE/
├── README.md                          # Documentación e instrucciones de reproducción
├── .gitignore                         # Exclusión de archivos temporales y auxiliares de LaTeX
│
├── EV-PRAC-01/                        # Evaluación de la Unidad I (Caso ALERTARÍO)
│   ├── main.tex                       # Transcripción fiel de la prueba escrita a mano
│   ├── main.pdf                       # PDF compilado desde main.tex
│   ├── referencias.bib                # Bibliografía utilizada en la plantilla
│   ├── logoband.png                   # Recurso gráfico institucional de la portada
│   └── evidencias/                    # Fotografías originales de las hojas escritas a mano
│       ├── hoja-01.jpg
│       ├── hoja-02.jpg
│       ├── hoja-03.jpg
│       └── hoja-04.jpg
│
├── EV-PRAC-02/                        # Evaluación de la Unidad I y II
│   ├── main.tex                       # Transcripción fiel de la prueba escrita a mano
│   ├── main.pdf                       # PDF compilado desde main.tex
│   ├── referencias.bib                # Bibliografía utilizada en la plantilla
│   ├── logoband.png                   # Recurso gráfico institucional de la portada
│   └── evidencias/                    # Fotografías originales de las hojas escritas a mano
│       ├── hoja-01.jpg
│       ├── hoja-02.jpg
│       ├── hoja-03.jpg
│       └── hoja-04.jpg
│
├── TA-IND-02/                         # Trabajo individual: priorización (Dominio N.º 6 - Cacao)
│   ├── main.tex                       # Informe principal en LaTeX
│   ├── main.pdf                       # PDF compilado desde main.tex
│   ├── referencias.bib                # Bibliografía en estilo IEEE (biblatex)
│   ├── secciones/                     # Secciones modulares del informe (.tex)
│   ├── datos/                         # Datos crudos (CSV) y script reproducible de cálculos
│   │   ├── kano_respuestas.csv
│   │   ├── votacion_ponderada.csv
│   │   └── calculos_priorizacion.py
│   └── evidencias/
│       └── MANIFIESTO.md              # Registro anonimizado y huellas SHA-256 (LOPDP)
│
├── 01_Trabajo_Autonomo/               # Otras entregas del componente TA
│   ├── TA-IND-01/                     # IEEE 29148 y tipos de requisitos
│   ├── TA-IND-03/                     # Modelos de datos, función y comportamiento
│   └── TA-IND-04/                     # Matriz de trazabilidad y análisis de impacto
│
├── 02_Practicas_Experimentales/       # Componente GA (PE-U)
│   ├── GA-SUM-01_PE-U1/               # Proceso de requisitos y framework IR
│   ├── GA-SUM-03_PE-U2/               # Elicitación y análisis
│   ├── GA-SUM-04_PE-U3/               # Especificación de requisitos (ERS)
│   ├── GA-SUM-05_PE-U4/               # Validación y aseguramiento de calidad
│   └── GA-SUM-07_PE-U5/               # IR ágil aplicada
│
├── 03_Proyecto_Fin_de_Curso/          # Entregas del PFC (TA-PFC)
│   ├── TA-PFC-E1/                     # Entrega 1: Visión, alcance y plan de elicitación
│   ├── TA-PFC-E2/                     # Entrega 2: Evidencias de campo, análisis y casos de uso
│   ├── TA-PFC-E3/                     # Entrega 3: ERS (IEEE 29148), UML e inspección
│   └── TA-PFC-E4/                     # Entrega final: ERS validado, backlog y métricas
│
└── 04_Evaluaciones/                   # Componente EV (Evaluaciones de unidades posteriores)
    ├── EV-SUM-02_U2/
    ├── EV-SUM-03_U3/
    ├── EV-SUM-04_U4/
    └── EV-SUM-05_U5/
```

> **Nota:** Cada carpeta de actividad contiene sus archivos fuente `.tex`, bibliografía `.bib`, datos o evidencias anonimizadas (cuando aplica) y el archivo final compilado `main.pdf`.

---

## Reproducibilidad y Compilación en LaTeX

Conforme a las normas de entrega y al **Criterio de Piso P2**, cada documento PDF puede regenerarse clonando el repositorio y ejecutando la secuencia de compilación documentada para su actividad.

### 1. Actividad Sumativa `TA-IND-02` (Priorización de Requisitos)

- **Dominio asignado (Sorteo N.º 6):** Asociación de productores de cacao: acopio y pagos
- **Archivo principal:** `TA-IND-02/main.tex`
- **PDF generado:** `TA-IND-02/main.pdf`
- **Datos y cálculos reproducibles:** `TA-IND-02/datos/kano_respuestas.csv`, `TA-IND-02/datos/votacion_ponderada.csv`, `TA-IND-02/datos/calculos_priorizacion.py`
- **Manifiesto de evidencias privadas (LOPDP):** `TA-IND-02/evidencias/MANIFIESTO.md`
- **Compilador LaTeX:** `pdflatex` (TeX Live 2024+ o MiKTeX actualizado)
- **Gestor bibliográfico:** `biber` (`biblatex` con estilo `ieee`)
- **Paquetes LaTeX requeridos:** `inputenc`, `fontenc`, `lmodern`, `babel` (`spanish`, `es-tabla`), `geometry`, `microtype`, `amsmath`, `array`, `tabularx`, `booktabs`, `colortbl`, `xcolor`, `enumitem`, `fancyhdr`, `lastpage`, `tcolorbox`, `csquotes`, `biblatex`, `hyperref`
- **Dependencias para reproducir cálculos:** Python 3.10+ con `pandas` y `scipy`

**Orden exacto de comandos para compilar `TA-IND-02/main.pdf`:**

```bash
cd TA-IND-02
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

**Reproducción de cálculos de Kano y correlación de Spearman:**

```bash
cd TA-IND-02/datos
python calculos_priorizacion.py
```

### 2. Evaluación de la Unidad I (`EV-PRAC-01`)

- **Archivo principal:** `EV-PRAC-01/main.tex`
- **PDF generado:** `EV-PRAC-01/main.pdf`
- **Compilador LaTeX:** `pdflatex` (TeX Live / MiKTeX) y `bibtex`
- **Paquetes LaTeX requeridos:** `inputenc`, `fontenc`, `helvet`, `geometry`, `graphicx`, `array`, `tabularx`, `longtable`, `pdflscape`, `colortbl`, `xcolor`, `enumitem`, `fancyhdr`, `lastpage`, `tcolorbox`, `amsmath`, `natbib`, `url`, `needspace`, `caption`, `hyperref`
- **Archivos auxiliares requeridos en la carpeta:** `referencias.bib` y `logoband.png`

**Orden exacto de comandos para compilar `EV-PRAC-01/main.pdf`:**

```bash
cd EV-PRAC-01
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

### 3. Compilación de Informes Generales (`biblatex` + `biber`)

Para el resto de actividades basadas en `biblatex` (estilo `ieee`):

- **Distribución recomendada:** TeX Live 2024+, MiKTeX o MacTeX
- **Compilador y gestor bibliográfico:** `pdflatex` + `biber`

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

---

## Estándar de Referencias Bibliográficas

- Todas las citas y fuentes siguen estrictamente el estilo **IEEE**.
- Conforme al **Criterio de Piso P4** y la dimensión **D6**, cada referencia corresponde a una obra real y verificable con sus metadatos exactos (autores, año, título, editorial o revista y DOI/ISBN).
- **Bibliografía base de la asignatura:**
  - ISO/IEC/IEEE 29148:2018 — *Systems and software engineering — Life cycle processes — Requirements engineering*.
  - ISO/IEC 25010:2023 — *Systems and software engineering — Product quality model*.
  - Klaus Pohl (2025) — *Requirements Engineering: Fundamentals, Principles, and Techniques* (2.ª ed.).
  - IEEE Computer Society (2024) — *Guide to the SWEBOK v4.0*.

---

## Integridad Académica, Protección de Datos y Uso de IA

Este repositorio opera bajo el **Código de Ética de la ACM**, la **Ley Orgánica de Protección de Datos Personales del Ecuador (LOPDP)** y las políticas del Encuadre:

1. **Autoría propia:** El contenido técnico, los modelos, los cálculos y la redacción corresponden a la autoría y verificación del estudiante.
2. **Protección de datos personales:** Ningún dato personal de terceros ni consentimiento firmado se publica en este repositorio público. Las evidencias originales se custodian en una carpeta institucional privada (`@uteq.edu.ec`) compartida con el docente y se registran únicamente mediante códigos anonimizados y huellas SHA-256 en el archivo `MANIFIESTO.md` correspondiente.
3. **Uso declarado de IA:** Cualquier empleo auxiliar de herramientas de inteligencia artificial (por ejemplo, revisión ortográfica o depuración de compilación en LaTeX) se declara explícitamente dentro de cada informe entregado indicando herramienta, versión, propósito y verificación realizada.

---

## Política de Commits y Trabajo Anticipado

- Las entregas regulares cierran los **sábados a las 23:59** de la semana correspondiente, mientras que las evaluaciones presenciales (`EV-PRAC-01`) se digitalizan hasta las **23:59 del mismo día** de la sesión.
- El historial de Git refleja trabajo sustantivo y distribuido en al menos tres días distintos dentro del plazo establecido para cada actividad.