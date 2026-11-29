## Actividad Sumativa: TA-IND-02 (Priorización de Requisitos)

- **Carpeta:** `TA-IND-02/`
- **Dominio asignado (Sorteo N.º 6):** Asociación de productores de cacao: acopio y pagos
- **Archivo principal:** `TA-IND-02/main.tex`
- **PDF generado:** `TA-IND-02/main.pdf`
- **Datos y cálculos reproducibles:** `TA-IND-02/datos/kano_respuestas.csv`, `TA-IND-02/datos/votacion_ponderada.csv`, `TA-IND-02/datos/calculos_priorizacion.py`
- **Manifiesto de evidencias privadas (LOPDP):** `TA-IND-02/evidencias/MANIFIESTO.md`

### Dependencias de compilación
- **Compilador LaTeX:** `pdflatex` (TeX Live 2024+ o MiKTeX actualizado)
- **Gestor bibliográfico:** `biber` (`biblatex` con estilo `ieee`)
- **Paquetes LaTeX requeridos:** `inputenc`, `fontenc`, `lmodern`, `babel` (spanish, es-tabla), `geometry`, `microtype`, `amsmath`, `array`, `tabularx`, `booktabs`, `colortbl`, `xcolor`, `enumitem`, `fancyhdr`, `lastpage`, `tcolorbox`, `csquotes`, `biblatex`, `hyperref`
- **Reproducción de cálculos:** Python 3.10+ con `pandas` y `scipy`

### Orden exacto de comandos para reproducir `main.pdf`
```bash
cd TA-IND-02
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

### Reproducción de cálculos de Kano y Spearman
```bash
cd TA-IND-02/datos
python calculos_priorizacion.py
```
