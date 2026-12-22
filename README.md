# AI Water Monitor 💧

Dashboard estático para explorar datos públicos y estimaciones transparentes sobre el consumo de agua asociado a servicios de inteligencia artificial.

## Incluye
- Reloj local y fecha.
- Cuenta atrás hasta la próxima medianoche local.
- Cambio automático de día en el registro local del navegador.
- Directorio de 22 empresas y servicios de IA.
- Búsqueda por empresa o servicio.
- Diseño adaptable a escritorio y móvil.
- Indicadores que distinguen datos desconocidos de consumos medidos.

## Política de datos
El proyecto no tiene acceso a la telemetría privada de los centros de datos. Por tanto, no inventa cifras ni presenta estimaciones como mediciones reales. Actualmente las 22 empresas aparecen como «Sin telemetría pública verificable» y el total verificado se muestra como desconocido.

Para añadir una cifra en el futuro se deberá documentar su fuente, fecha, región, unidad, periodo y metodología, además de indicar si representa agua directa o indirecta y si es medida, reportada o estimada.

El cambio de día a medianoche solo reinicia la ventana de reporte local del dashboard. No significa que el consumo real de una empresa se reinicie.

## Empresas incluidas
OpenAI, Google, Anthropic, Microsoft, Meta, xAI, DeepSeek, Alibaba, Baidu, ByteDance, Mistral, Moonshot, Z.ai, MiniMax, Perplexity, NVIDIA, Adobe, Amazon, Cohere, ElevenLabs, Midjourney y Runway.

## Ejecutar
Abre `index.html` en un navegador moderno. También se puede desplegar como sitio estático en GitHub Pages o Vercel.

## Estado
Primera versión de la interfaz. No conectada a fuentes automáticas de consumo.
