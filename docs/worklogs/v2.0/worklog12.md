# Worklog 12 (v2.0) | Prev: [[worklog11]]
- **Estado:** PASS
- **Invariantes Cubiertos:** Traducción integral al inglés técnico claro de las 6 figuras (`reporte/scripts/modelado_y_figuras.py`), el reporte LaTeX (`reporte/reporte_final_bicopter.tex`) y la bibliografía (`reporte/referencias.bib`); corrección de recortes en Figs. 5B y 6C; compilación limpia en **5 páginas** (`Tectonic 0.17.0`, `EXIT=0`, `OVERFULL=0`, `0` `??`); auditoría visual completa vía `pypdfium2`; PDF abierto en pantalla y push exitoso a `origin/reporte-final-dsp-control`.

---

## 1. Traducción y Ajustes Realizados
- **`reporte/scripts/modelado_y_figuras.py` (6 figuras `.pdf` + `.png` 300 DPI regeneradas):**
  - Todas las etiquetas, títulos, ejes, leyendas y anotaciones traducidas al inglés (`Reference`, `Deadband`, `Discrete PID + Mixer`, `ESC Actuators`, `2-DOF Plant`, `Winning DSP Block`, `Smoothness Score (0–100)`, `Hover base (58%)`, `y_filt[k]`, `z_raw`, `θ_raw`, `u_L, u_R`, `Median3`).
  - **Fix Fig. 5B:** Título ajustado (`B) Z-Plane Pole-Zero Map (Ts = 0.05 s)`) con `tight_layout(pad=1.2)` — verificado sin recorte en el borde derecho.
  - **Fix Fig. 6C:** Leyenda compacta (`Left ESC (GPIO25)`, `Right ESC (GPIO26)`, `Hover base (58%)`, `fontsize=6.8`) — verificada 100% dentro de los ejes sin salirse por la izquierda.
- **`reporte/reporte_final_bicopter.tex`:**
  - Eliminado `babel[spanish]` para usar el inglés nativo de `IEEEtran` (`Abstract`, `Index Terms`, `Fig.`, `TABLE I`, `References`).
  - Traducido todo el documento (título, afiliación, resumen, secciones I–VI, `TABLE I`, pies de figura y notación $\operatorname{clamp}$, $e_{\text{db}}$, $u_L/u_R$), conservando intactos los autores (`Leonardo Monter Rizo` y `Erick Adrián Ruiz Echeverría` con `% EDITAR AUTORES AQUI`), ecuaciones, cifras y la maquetación exacta de **5 páginas** (`placeins`, `\FloatBarrier` antes de `Conclusions` y `References`, `@IEEEtranBSTCTL` activo).
- **`reporte/referencias.bib`:**
  - Restaurados títulos originales en inglés de Cayetano y hojas de datos (`BNO055`, `VL53L0X`, `ESP32`), marcando los apuntes de Vignolo Barchiesi y Eslava Escobar con `(in Spanish)`, manteniendo `CTLdash_repeated_names = "no"` y protección `{...}` en acrónimos.

---

## 2. Verificación Focalizada y Git
- **Compilación:** `Tectonic 0.17.0` -> `EXIT=0`, `OVERFULL=0`, **`5` páginas** (`325.8 KiB`), `0` referencias `??`.
- **Auditoría visual (`pypdfium2`):** Las 5 páginas inspeccionadas sin recortes ni desbordes; `References` (`[1]`–`[10]`) cierra al final de la página 5 sin figuras intercaladas ni posteriores.
- **Limpieza y apertura:** Temporales `.aux/.log/.out/.bbl/.blg` y PNGs temporales eliminados; `reporte/reporte_final_bicopter.pdf` abierto en pantalla.
- **Push:** Confirmado en `origin/reporte-final-dsp-control`.
