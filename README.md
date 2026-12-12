# cal-diy-arm

Compila [calcom/cal.diy](https://github.com/calcom/cal.diy) (MIT) como imagen `linux/arm64` en un runner ARM nativo de GitHub y la publica en `ghcr.io/oviazcan/cal-diy`. Upstream dejó de publicar imágenes después de v6.2.0.

- Se corre a mano (Actions → build-cal-diy-arm64 → Run workflow) con el SHA de upstream a compilar.
- La URL pública se incrusta en el build desde la variable de repo `WEBAPP_URL`.
- Registro de usuarios desactivado en el build (`NEXT_PUBLIC_DISABLE_SIGNUP=true`).
- Sin secretos: `NEXTAUTH_SECRET`, `CALENDSO_ENCRYPTION_KEY` y la base de datos se ponen al ejecutar.
