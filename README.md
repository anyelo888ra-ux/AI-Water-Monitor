# AI Water Monitor 💧

Observatorio web independiente para explorar empresas de IA y reunir datos públicos sobre el consumo de agua asociado a sus servicios.

## Diseño y funciones
- Dashboard oscuro, adaptable a escritorio y móvil.
- Reloj local en vivo y cuenta atrás hasta la próxima medianoche.
- Reinicio de la ventana diaria local; no representa un reinicio del consumo físico de los centros de datos.
- Directorio de las 22 empresas y servicios definidos para este proyecto.
- Búsqueda por empresa o producto de IA.
- Iconos de compañía y de servicio consultados desde imágenes de páginas de Wikipedia cuando están disponibles; se usa un símbolo de respaldo cuando no hay miniatura.
- Easter egg: escribe `amogus` o pulsa siete veces el logotipo.
- Favicon SVG, banner de marca, metadatos Open Graph/Twitter, datos estructurados, sitemap y robots.txt.
- Archivo de verificación HTML de Google en la raíz.

## Política de transparencia
Este proyecto no tiene acceso a la telemetría privada de los centros de datos. No inventa cifras ni presenta estimaciones como mediciones reales. Las empresas aparecen como «Sin telemetría pública verificable» hasta que haya datos trazables.

Toda cifra futura debe incluir fuente, fecha, región, unidad, periodo, metodología y clasificación (medida, reportada o estimada), separando agua directa e indirecta. Los datos desconocidos no son cero.

## Directorio
OpenAI (ChatGPT/GPT), Google (Gemini/DeepMind), Anthropic (Claude), Microsoft (Copilot), Meta (Meta AI/Llama), xAI (Grok), DeepSeek, Alibaba (Qwen), Baidu (ERNIE), ByteDance (Doubao), Mistral (Le Chat), Moonshot (Kimi), Z.ai (GLM), MiniMax, Perplexity, NVIDIA, Adobe (Firefly), Amazon (Bedrock/Nova), Cohere (Command), ElevenLabs, Midjourney y Runway.

## Deploy: GitHub Pages
URL prevista: https://anyelo888ra-ux.github.io/AI-Water-Monitor/

1. En GitHub abre **Settings → Pages**.
2. En **Build and deployment**, selecciona **GitHub Actions** como Source.
3. El workflow `.github/workflows/pages.yml` publica automáticamente cada push a `main`.

También se puede importar el repositorio en Vercel como proyecto estático.

## Indexación
- Sitemap: https://anyelo888ra-ux.github.io/AI-Water-Monitor/sitemap.xml
- Robots: https://anyelo888ra-ux.github.io/AI-Water-Monitor/robots.txt
- Google verification file: `google9bff046b1306e7e3.html`

Después de que el sitio esté publicado, añade la propiedad de prefijo de URL en Google Search Console y solicita verificación mediante el archivo HTML. Para Bing Webmaster Tools se puede importar la propiedad verificada de Google o completar su propio proceso de verificación y enviar el sitemap. Brave debe poder rastrear la página; no existe garantía de inclusión inmediata.

El archivo de Google debe conservar exactamente su nombre y contenido de verificación. El easter egg vive en la página principal, no dentro del archivo de verificación.

## Desarrollo local
Abre `index.html` en un navegador moderno o usa cualquier servidor estático local.

## Estado
Primera versión visual y SEO técnico básico. Los iconos de Wikipedia dependen de la disponibilidad de su API y las cifras reales aún no están conectadas a fuentes automáticas.
