- **Interfaz completamente en español.** Las dos apps —la del televisor y la del celular— están traducidas al español latinoamericano, sin textos en inglés.
- **Actualizaciones firmadas con la clave de este proyecto.** La app del celular revisa las actualizaciones en su propio repositorio y solo acepta paquetes firmados con el certificado del proyecto; también instala la app del televisor desde el celular.
- **Corrección de seguridad en el instalador.** El script de instalación valida los nombres de paquete antes de enviarlos al televisor.

**Install:** phone app first (`tv-hero-phone`), then update the TV from the phone (Settings → About → Software Update). SHA-256 checksums are in `update.json`.
