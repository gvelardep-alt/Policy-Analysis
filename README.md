# Lupa de Pólizas

Herramienta web para analizar pólizas de seguros en PDF: extrae automáticamente tipo de póliza, aseguradora, vigencia, asegurados, coberturas, exclusiones, garantías y aspectos críticos. Permite comparar varias pólizas lado a lado y generar una síntesis con IA.

Es un único archivo `index.html` sin build ni dependencias que instalar: se publica directo en GitHub Pages.

## Cómo funciona

La página llama a la API de Claude **directamente desde tu navegador** usando el patrón "trae tu propia clave": tú ingresas tu API key de Anthropic una vez y queda guardada **solo en tu navegador** (`localStorage`). La clave nunca se sube al repositorio ni se comparte.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub.
2. Sube `index.html` (y este `README.md`).
3. Ve a **Settings → Pages**.
4. En **Source**, elige la rama `main` y la carpeta `/ (root)`. Guarda.
5. En 1–2 minutos tu herramienta estará en `https://TU-USUARIO.github.io/TU-REPO/`.

## Usar la herramienta

1. Abre la página y haz clic en **Configurar clave**.
2. Pega tu API key de Anthropic (la obtienes en https://console.anthropic.com/settings/keys). Elige modelo (Sonnet 4.6 por defecto). Guarda.
3. Arrastra una o varias pólizas en PDF. Cada una se analiza por separado.
4. Con 2 o más pólizas se activa la pestaña **Comparativo**.

## Seguridad — lee esto

- **Nunca escribas tu API key dentro de `index.html` y la subas al repo.** Si el repositorio es público, cualquiera podría leerla y gastar tu cuenta. La clave siempre se ingresa en pantalla.
- Cada análisis consume tokens de tu cuenta de API de Anthropic (tiene costo, separado de tu suscripción de Claude.ai).
- Funciona mejor con PDFs digitales (con texto). Con documentos escaneados la lectura es por visión y la confianza puede bajar; eso se refleja en la tarjeta.
- La extracción es asistida por IA: valida siempre los datos críticos contra el condicionado original antes de decidir.

## ¿Multiusuario sin que cada persona ponga su clave?

Para eso conviene un pequeño proxy (Cloudflare Worker o función de Vercel, ambos gratis) que guarde la clave del lado del servidor. GitHub Pages serviría solo el frontend y las llamadas pasarían por el proxy. Es el siguiente paso si quieres exponer la herramienta al equipo sin repartir claves.
