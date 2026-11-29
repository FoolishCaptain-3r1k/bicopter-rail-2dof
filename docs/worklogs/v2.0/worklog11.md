# Worklog 11 (v2.0) | Prev: [[worklog10]]
- **Estado:** PASS
- **Invariantes Cubiertos:** Traducción al 100% al español de figuras, prosa, tabla y bibliografía; eliminación de guion de autor repetido en `[8]` (`IEEEtranBSTCTL`); compactación y reordenamiento de flotantes (`placeins` + `\FloatBarrier`) logrando maquetación en **5 páginas completas** con **`Referencias` estrictamente al final**, cero figuras posteriores o intercaladas, `0` errores y `0` `Overfull`.

---

## 1. Ajustes de Idioma (100% Español)
- **`reporte/scripts/modelado_y_figuras.py` (6 figuras regeneradas en `.pdf` + `.png` 300 DPI):**
  - `fig1`: `Antisaturación`, `Base` / `u_I, u_D`, `z_cruda, θ_crudo`, `y_filt[k]`, `Mediana3`, `Latido HB > 350 ms`.
  - `fig2`: títulos/ejes compactos en español (`Desplaz. ToF (mm)`, `PSD ruido (ventana Hann)`, `Corte Butter2`) y bandas sin superposición.
  - `fig3`: `Puntaje de suavidad (0–100)`, `Desv. est. ruido (mm)`, `Pico a pico (mm)` y etiquetas cortas (`EMA 0.30`, `SMA N=5`, `Butter2 1.5Hz`, `Bessel2 2.0Hz`, `Cheby1-2 1.8Hz`) sin choque con el título del subpanel C.
  - `fig4`: `Mediana3`, `Base equilibrio (58% = 1580 µs)`, `ylim(-12, 6.5)` en ángulo para despejar la leyenda.
  - `fig5`: `frente a Vuelo Real`.
  - `fig6`: `Base segura`, `Cardán→Cuaternión`, `registro CSV`, `Solución protección ESC`, `SSE en vivo`, `en memoria ESP32`.
- **`reporte/reporte_final_bicopter.tex`:**
  - Autores actualizados (`% EDITAR AUTORES AQUI` conservado): `Leonardo Monter Rizo` y `Erick Adrián Ruiz Echeverría`.
  - Anglicismos eliminados: `failsafe` -> `modo de protección`, `rematch` -> `prueba de desempate`, `PWM Jitter` -> `Fluct. PWM (%)`, `Score` -> `Puntaje`, `clamp` -> `acotar`, `anti-windup` -> `protección anti-saturación integral`, `gimbal lock` -> `bloqueo de cardán`, `jitter` -> `fluctuación PWM`, `offline` -> `sin conexión`, `baud` -> `baudios`, `DPI` -> `PPP`.
- **`reporte/referencias.bib`:**
  - Títulos traducidos al español con `(en inglés)` en fuentes cuyo archivo original está en inglés; protección `{...}` para acrónimos (`FIR/IIR`, `Butterworth`, `Chebyshev`, `PID`, `DTFT`, `Z`).
  - Bloque `@IEEEtranBSTCTL{IEEEexample:BSTcontrol, CTLdash_repeated_names = "no"}` activado en `.tex` para mostrar `I. Cayetano` completo en `[8]`.

---

## 2. Maquetación y Ubicación Exacta Página por Página (`5` Páginas Totales)
- **Página 1:** Título, autores, `Resumen`, `Palabras clave`, `I. Introducción y Evolución del Prototipo`, `II. Arquitectura del Sistema Retroalimentado`.
- **Página 2:** `Figura 1` (`fig6_evolucion_proyecto.pdf`), cierre de `II`, `III. Análisis Espectral y Selección del Filtro Digital` (`III-A`, `III-B`, `III-C` con Ec. 1), inicio `IV-A` (Ec. 2).
- **Página 3:** `Figura 2` (`fig1_diagrama_retroalimentado.pdf`), `Tabla I` (5 filtros en vuelo real), `Figura 3` (`fig2_espectro_fft_ruido.pdf`, 1 columna), Ecs. 3–4, `IV-B` (Ec. 5).
- **Página 4:** `Figura 4` (`fig3_comparativa_filtros.pdf`), Ecs. 6–8, `IV-C` (Modelo en Espacio de Estados 2-DOF), inicio `V. Resultados Experimentales en Vuelo Senoidal`.
- **Página 5:** `Figura 5` (`fig5_identificacion_y_polos.pdf`), `Figura 6` (`fig4_vuelo_ganador_senoidal.pdf`, 1 columna), cierre de `V`, `\FloatBarrier`, `VI. Conclusiones`, `\FloatBarrier`, **`Referencias` (`[1]`–`[10]`)** cerrando limpiamente al pie de la columna derecha sin páginas sobrantes ni figuras posteriores.

---

## 3. Verificación Focalizada y Git
- **Compilación:** `Tectonic 0.17.0` -> `EXIT=0`, `OVERFULL=0`, `5` páginas (`328.3 KiB`), `0` referencias `??`.
- **Auditoría visual:** Las 5 páginas renderizadas vía `pypdfium2` se revisaron íntegramente; temporales `.aux/.log/.out/.bbl/.blg` y PNGs temporales eliminados; PDF abierto en pantalla.
- **Archivos modificados:** `reporte/scripts/modelado_y_figuras.py`, `reporte/figuras/fig{1..6}_*.{pdf,png}`, `reporte/reporte_final_bicopter.tex`, `reporte/referencias.bib`, `reporte/reporte_final_bicopter.pdf`, `docs/worklogs/v2.0/worklog11.md`.
- **Push:** Confirmado en rama `origin/reporte-final-dsp-control`.
