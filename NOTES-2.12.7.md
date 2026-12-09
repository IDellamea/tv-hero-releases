- **El TV deja de quedarse sin servicio después de un reinicio.** Si Android saca el guardián de la lista de accesibilidad (un crash al arrancar, un limpiador del televisor o un cierre forzado), el Inicio lo vuelve a poner solo, sin depuración y sin tocar nada. Antes el televisor se veía perfecto y el teléfono no lo encontraba nunca.
- **Los servidores del TV ya no se caen al reconectarse.** Si Android vuelve a enganchar el servicio, arrancar un segundo servidor sobre el mismo puerto ya no lo marca como caído.
- **Medición del arranque.** Con `adb shell setprop log.tag.TvHeroStart DEBUG` la app del TV registra cuánto tarda cada etapa al abrir. Sin esa etiqueta no cuesta nada.

**Install:** phone app first (`tv-hero-phone`), then update the TV from the phone (Settings → About → Software Update). SHA-256 checksums are in `update.json`.
