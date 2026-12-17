# alo-directorio

Directorio curado de Alo publicado como archivos estáticos. Lo genera
`tools/publish_directory.py` del proyecto Alo; **no editar a mano**.

- `manifest.json` — versión, URLs, tamaños y SHA-256 de la lista vigente.
- `manifest.json.sig` — firma Ed25519 (Base64) de `manifest.json`. La app la
  verifica con la clave pública embebida y descarta cualquier cosa que no coincida.
- `dir/v{N}.bin` / `dir/v{N}.lbl` — índice de hashes y etiquetas (inmutables).

Solo contiene números públicos de empresas y entidades.
