# 🌿 Holos — Bienestar Integral

Aplicación personal para el seguimiento del bienestar holístico, cubriendo seis dimensiones del ser humano:

| Dimensión | Qué mide |
|---|---|
| 🫀 Física | Sueño, ejercicio, hidratación, energía |
| 🧠 Mental | Energía mental y pausas conscientes |
| 💗 Emocional | Estado de ánimo diario |
| 🕊️ Espiritual | Gratitud y meditación |
| 🤝 Social | Conexiones significativas del día |
| 📚 Intelectual | Aprendizaje diario |

## Funciones

- **Hoy** — check-in diario: ánimo, energía, sueño, ejercicio, meditación, agua, conexión social, aprendizaje, gratitud y diario personal. Racha de días y equilibrio del día.
- **Hábitos** — hábitos personalizados por dimensión, con racha 🔥 al completarlos cada día.
- **Metas** — objetivos semanales (hábitos, ejercicio, meditación, check-ins, sueño, agua, gratitud, conexión social, aprendizaje) con progreso calculado automáticamente desde tus check-ins y hábitos.
- **Progreso** — barras de equilibrio holístico, gráficas de ánimo/energía y sueño (7/30/90 días), e **insights automáticos**: patrones detectados en tus datos ("los días que meditas tu ánimo es mejor", tu mejor día de la semana, tendencia vs la semana pasada…).
- **Resumen mensual** — reporte del mes (días registrados, promedios, totales, mejor racha, hábito más constante, revisiones semanales) listo para **imprimir o guardar como PDF** 🖨️.
- **Recordatorio diario** 🔔 — elige una hora y, si aún no has hecho tu check-in, la app te lo recuerda con un aviso (y notificación del sistema si das permiso; funciona mientras la app esté abierta o instalada).
- **Diario** — historial de registros y **revisión semanal guiada**: preguntas de reflexión (logro, desafío, gratitud, mejora) con calificación de la semana.
- **Tema claro/oscuro** y **exportar/importar respaldo** en JSON.
- **PWA**: instalable en el celular con modo offline (al servirse desde una URL, ver abajo).

## Cómo usarla

### Opción 1 — Archivo local (sin instalación)

1. Descarga la carpeta `wellness-app` y abre `index.html` en cualquier navegador moderno.
2. ¡Listo! Tus datos se guardan **localmente en tu dispositivo** (localStorage). Nada sale a internet.

### Opción 2 — En el celular como app (GitHub Pages)

1. En GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: `master` / (root) → Save** (después de hacer merge del PR).
2. En unos minutos la app quedará en:
   `https://<tu-usuario>.github.io/<repo>/wellness-app/`
3. Ábrela en el celular y usa **"Agregar a pantalla de inicio"**: se instala como app con ícono propio y funciona sin conexión.

> ⚠️ Los datos viven en el navegador donde la uses; el archivo local y la versión web guardan datos por separado. Usa **⇅ exportar/importar** para moverlos entre dispositivos.

## Tecnología

HTML + CSS + JavaScript puro. Sin dependencias, sin build, sin cuentas, sin servidores. El service worker (`sw.js`) da soporte offline cuando se sirve por HTTPS.
