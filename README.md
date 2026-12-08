# OEE & KOSU Tracker — versión mejorada

Aplicación web adaptable a iPhone para captura de producción por bloque horario.

## Cambios incluidos
- Los minutos de descanso se descuentan una sola vez del bloque; no se multiplican por operadores.
- Los minutos efectivos se calculan automáticamente: duración del bloque − descanso programado.
- Los segundos-hombre se calculan como minutos efectivos × 60 × número de operadores.
- Meta OEE fija en 100%.
- Botón **Agregar paro** para registrar varios paros independientes por bloque horario.
- Campo **Nombre de línea** junto al Modelo / Número de Parte y guardado en historial y PDF.
- Conserva historial local, gráficas y exportación PDF del proyecto base.

## Publicar en GitHub Pages
1. Descomprime el ZIP.
2. Sube el contenido de esta carpeta a la raíz de tu repositorio.
3. En GitHub entra a **Settings → Pages**.
4. Selecciona la rama `main` y la carpeta `/(root)`.
5. Guarda y abre la URL que GitHub Pages te proporcione.

## Notas
- El historial y la configuración se almacenan en el navegador mediante `localStorage`; no se sincronizan automáticamente entre dispositivos.
- Tailwind, Chart.js y jsPDF se cargan desde CDN, por lo que algunas funciones requieren conexión a internet.
- Valida las fórmulas y los criterios de OEE con el estándar vigente de tu planta antes de usar reportes oficiales.
