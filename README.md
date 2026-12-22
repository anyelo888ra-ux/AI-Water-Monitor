# AI Water Monitor 💧

Observatorio web independiente para explorar empresas de IA y visualizar referencias públicas sobre el uso de agua asociado a centros de datos.

## Contador global
El contador principal es una **estimación de referencia mundial para centros de datos**, no una medición en vivo ni una cifra exclusiva de IA.

Base usada por la Agencia Internacional de Energía (IEA), para 2025:
- 885.000 millones de litros de consumo de agua asociado a centros de datos.
- 240.000 millones de litros de uso directo dentro de los centros de datos.
- Casi el 40% del total se asocia a la generación de electricidad.
- El resto se asocia a fabricación de semiconductores y suministro primario de energía.

Fuente: International Energy Agency, *World Energy Outlook 2026*, recuadro 1.10 y figura 1.39. https://www.iea.org/reports/world-energy-outlook-2026

La página distribuye el total anual uniformemente entre 365 días y 86.400 segundos para producir una tasa de referencia que se actualiza cada segundo. El contador diario arranca a las 00:00 UTC y muestra por separado la hora local del visitante. El desglose es aproximado porque la IEA informa proporciones redondeadas.

**Límite importante:** el total incluye centros de datos que no ejecutan IA, además de otros usos de agua de la cadena de suministro. No existe en este panel un desglose mundial público, completo y comparable del consumo exclusivo de las 22 empresas listadas. No debe interpretarse como el consumo exacto actual de esas compañías.

## Funciones
- Reloj local y fecha.
- Contador global estimado que se actualiza cada segundo.
- Desglose aproximado: refrigeración directa, generación eléctrica y fabricación/suministro energético.
- Reinicio diario sincronizado a las 00:00 UTC.
- Directorio de 22 empresas y servicios de IA.
- Búsqueda por empresa o servicio.
- Iconos consultados desde Wikipedia, con favicon web como alternativa.
- Easter egg: escribe `amogus` o pulsa siete veces el logotipo.
- Favicon SVG, banner, Open Graph, Twitter Cards, datos estructurados, sitemap y robots.txt.

## Transparencia
Las cifras desconocidas no se convierten en cero. El contador es una extrapolación uniforme de una referencia anual histórica y no refleja variaciones por hora, ubicación, carga de servidores o tecnología de refrigeración.

Toda nueva cifra específica de una empresa deberá incluir fuente, fecha, región, unidad, periodo, metodología y clasificación (medida, reportada o estimada), separando agua directa e indirecta.

## Directorio
OpenAI (ChatGPT/GPT), Google (Gemini/DeepMind), Anthropic (Claude), Microsoft (Copilot), Meta (Meta AI/Llama), xAI (Grok), DeepSeek, Alibaba (Qwen), Baidu (ERNIE), ByteDance (Doubao), Mistral (Le Chat), Moonshot (Kimi), Z.ai (GLM), MiniMax, Perplexity, NVIDIA, Adobe (Firefly), Amazon (Bedrock/Nova), Cohere (Command), ElevenLabs, Midjourney y Runway.

## Deploy: GitHub Pages
URL prevista: https://anyelo888ra-ux.github.io/AI-Water-Monitor/

En GitHub abre **Settings → Pages** y selecciona **GitHub Actions** como Source. El workflow `.github/workflows/pages.yml` publica automáticamente cada push a `main`.

## Indexación
- Sitemap: https://anyelo888ra-ux.github.io/AI-Water-Monitor/sitemap.xml
- Robots: https://anyelo888ra-ux.github.io/AI-Water-Monitor/robots.txt
- Google verification file: `google9bff046b1306e7e3.html`

La publicación e indexación dependen de los buscadores; el sitemap no garantiza inclusión inmediata.

## Desarrollo local
Abre `index.html` en un navegador moderno o usa cualquier servidor estático local.
