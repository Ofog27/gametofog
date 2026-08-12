# Compositor GAMET · FIR Punta Arenas (SCCZ)

Herramienta web para generar propuestas de GAMET (área forecast) para la FIR Punta Arenas (SCCZ) BLW FL150.

## 🚀 Características

- **Validez automática**: 4 slots diarios (00/06, 06/12, 12/18, 18/00 UTC)
- **Multi-modelo**: ECMWF + GFS via Windy API
- **Peligros por zona**: ICE, TURB, SFC WSPD, SFC VIS con bandas geográficas
- **SECN II completa**: PSYS (centros L/H), WIND/T (6 niveles × 3 zonas), CLD, FZLVL, MNM QNH, VA
- **Verificación integrada**: Enlaces a GRAMET, SIGWX/GFA, Ventusky, foremap sinóptico
- **APG generado**: Análisis y Pronóstico General sinóptico (48h)
- **Confianza dinámica**: Estimación de fiabilidad por elemento
- **Comparación visual**: Referencia vs. propuesta lado a lado

## 📋 Uso

1. Selecciona la validez requerida (00/06, 06/12, 12/18, 18/00)
2. Click en **"Generar GAMET requerido"**
3. Revisa la propuesta en el panel derecho
4. Ajusta manualmente los campos SECN I/II según criterio del pronosticador
5. Consulta GRAMET/SIGWX/Ventusky para verificación
6. Copia o descarga el mensaje final

## ⚙️ Fuente de datos

- **API**: Windy Point Forecast v2 (ECMWF + GFS)
- **Zonas**: 3 puntos representativos de la FIR (S47-S51, S51-S55, S55-S60)
- **Niveles**: Surface + 950/925/900/850/800/700/600/500 hPa
- **Altitudes GAMET**: 2000/5000/7000/10000/12000/15000 FT (interpolación vertical)

## 🔧 Configuración

La API key de Windy está en la línea ~183 del `index.html`:

```javascript
const WINDY_API_KEY = "zC5HuJdUGVW9LVyWfP5IqCb9pgXmjPbb";
```

**Para cambiarla**: edita esa línea y redeploya.

## 📖 Normativa

Cumple con:
- DAP 03 08 Apéndice 7 (Plantilla GAMET FACH)
- OACI Anexo 3 / Doc 8896 (formato TAC)

## ⚠️ Disclaimer

**Producto de apoyo.** NO constituye emisión oficial. Requiere validación y firma de pronosticador meteorológico aeronáutico autorizado por la DGAC.

## 📝 Licencia

Uso interno FACH. No redistribuir sin autorización.
