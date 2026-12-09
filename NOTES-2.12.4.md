- **El TV se encuentra aunque el router no deje pasar el anuncio por nombre.** Si el descubrimiento por DNS-SD no devuelve nada, la app recorre las direcciones de la red de casa en el puerto de tv-hero y confirma con `/v1/info` que quien contesta es tv-hero. La dirección que tenga el router deja de importar.
- **Cuando no hay ningún TV, lo dice.** Antes la lista quedaba "Buscando…" para siempre; ahora avisa que no encontró ninguno y sugiere revisar la conexión o escribir la dirección.

**Install:** phone app first (`tv-hero-phone`), then update the TV from the phone (Settings → About → Software Update). SHA-256 checksums are in `update.json`.
