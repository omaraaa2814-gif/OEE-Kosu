# OEE & KOSU Tracker — versión mejorada

Aplicación web adaptable a iPhone para captura de producción por bloque horario.

## Cambios incluidos
- El descanso capturado representa el total combinado entre todos los operadores; se resta una sola vez.
- Minutos-hombre efectivos = (duración del bloque × número de operadores) − descanso capturado.
- Segundos-hombre = minutos-hombre efectivos × 60; no se vuelve a multiplicar por operadores.
- Ejemplo: bloque de 60 min, 2 operadores y 35 min de descanso total → 120 − 35 = 85 min-h → 5,100 segundos-hombre.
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
