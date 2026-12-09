- **Medición del arranque.** La app del TV registra cuánto tarda cada etapa al abrir (configuración, vistas, paquetes, grilla) cuando se activa la etiqueta `TvHeroStart` con `adb shell setprop log.tag.TvHeroStart DEBUG`. Sin esa etiqueta no cuesta nada: es la base para optimizar el arranque con datos y no a ojo.

**Install:** phone app first (`tv-hero-phone`), then update the TV from the phone (Settings → About → Software Update). SHA-256 checksums are in `update.json`.
