# 📊 Estadística — Unidad 3: Ley De Grandes Numeros

**Universidad Nacional de Loja — FEIRNNR | Carrera de Ingeniería en Computación**

**Asignatura:** Teoría de la Distribución y Probabilidad

**Ciclo:** 2do "A" | **Grupo:** H

**Docente:** Cristian Ramiro Narváez Guillén

**Estudiante:** José Valencia

---

## 📁 Dataset Regional

Todos los análisis de este repositorio se aplican sobre el dataset oficial
de **Remuneraciones e Ingresos Adicionales del Municipio de Loja**,
obtenido del portal de transparencia institucional LOTAIP 2023.

| Característica | Valor |
|---|---|
| Registros | 2,883 empleados municipales |
| Variables | 12 |
| Variable principal de análisis | Remuneración Mensual Unificada |
| Regímenes laborales | LOSEP, Código de Trabajo, LOSEP-SOC, LOSEP-CONCEJAL |

📂 Archivo: [`dataset/3._remuneraciones_ingresos_adicionales.xlsx`]

---

## 📚 Contenido de la Unidad 2


### APE 10 — Pruebas de Hipótesis Paramétricas
📂 [`APE_010_Pruebas_Hipotesis`]

Se implementaron pruebas de hipótesis Z y T de Student uni y
bimuestrales. Se validó que el consumo de sensores (t=3.54,
p=0.0004) difiere significativamente del valor declarado por el
fabricante, y que los tiempos de carga (t=2.91, p=0.011) superan
la meta de 2.6 segundos. Sobre el dataset regional se rechazó
H₀: μ=$1,200 con t=-98.47 y p≈0, evidenciando que la remuneración
media real ($713.81) dista ampliamente de ese valor referencial.
Se demostró el fenómeno de **significancia estadística vs práctica**:
con n=100,000 cualquier diferencia mínima se vuelve detectable.

**Librerías:** `scipy.stats`, `numpy`, `matplotlib`

---

### APE 11 — Pruebas de Hipótesis para Dos Muestras
📂 [`APE_011_DosMuestras`]

Se implementaron pruebas de hipótesis para comparación entre grupos.
En la **Tarea 1 (A/B Testing)** se comparó el consumo de RAM entre
dos algoritmos independientes (Algo A: μ=118.91 MB vs Algo B:
μ=126.71 MB), obteniendo t=-2.5362 y p=0.0133, rechazando H₀ y
confirmando diferencia significativa. En la **Tarea 2 (Muestras
Pareadas)** se evaluó el impacto de un nuevo firewall sobre la
latencia de los mismos servidores antes y después, obteniendo
t=12.3359 y p=3.28×10⁻⁹, evidenciando una reducción significativa
de 3.33 ms en promedio. El análisis ANOVA de 1 factor y pruebas
Post-Hoc Tukey serán abordados en la Unidad 3.

**Librerías:** `numpy`, `scipy.stats`, `matplotlib`, `seaborn`

---

## 📝 Bitácora de Autoevaluación
📂 [`bitacora/bitacora_autoevaluacion.md`]

---

## 🔧 Tecnologías utilizadas

| Herramienta | Versión | Uso |
|---|---|---|
| Python | 3.10+ | Lenguaje base |
| pandas | 2.x | Manipulación del dataset |
| numpy | 1.x | Cálculos numéricos |
| scipy.stats | 1.x | Pruebas estadísticas |
| matplotlib | 3.x | Visualizaciones |
| seaborn | 0.x | Gráficos estadísticos |
| Google Colab | — | Entorno de desarrollo |

---

## 📖 Referencias

[1] R. E. Walpole, R. H. Myers, S. L. Myers, y K. Ye,
*Probabilidad y estadística para ingeniería y ciencias*,
9na ed. Pearson Educación, 2012.

[2] W. McKinney, *Python for Data Analysis*, 3ra ed.
O'Reilly Media, 2022.

[3] SciPy Developers, "scipy.stats Documentation," *SciPy.org*,
2024. [Online]. Disponible:
https://docs.scipy.org/doc/scipy/reference/stats.html.

[4] J. L. Devore, *Probability and Statistics for Engineering
and the Sciences*, 9th ed. Cengage Learning, 2016.

[5] D. C. Montgomery y G. C. Runger, *Applied Statistics and
Probability for Engineers*, 6th ed. Wiley, 2014.
