# Semáforo 3D · Grupo 8

Sitio de la presentación del cruce adaptativo. El formulario web envía el reporte al equipo de la maqueta cuando su puente está en línea. El panel de solo lectura se abre desde **Entrar al panel de operadores** y requiere la clave del equipo.

## Enlazar el puente para la presentación

1. En la PC que tiene acceso al ESP32, inicia el puente y el túnel siguiendo la [guía del repositorio privado](https://github.com/dfxchristian/semaforo-adaptativo-3d/blob/main/docs/PUENTE_HTTPS.md). Ese repositorio incluye el firmware y el prompt de Codex para el equipo.
2. En este repositorio público, abre [Settings → Secrets and variables → Actions → Variables](https://github.com/dfxchristian/semaforo-adaptativo-3d-web/settings/variables/actions). Crea o edita `PUENTE_HTTPS` en **Repository variables**. Pega el mismo origen HTTPS usado como `--origen` al arrancar el puente. Ejemplo de formato `https://ejemplo.trycloudflare.com`. El valor se publica en el navegador. La clave de operador se ingresa en la PC.
3. Abre el [workflow Publicar web del semáforo](https://github.com/dfxchristian/semaforo-adaptativo-3d-web/actions/workflows/deploy-pages.yml), pulsa **Run workflow** en `main` y espera a que termine. Confirma el valor en [config.js](https://dfxchristian.github.io/semaforo-adaptativo-3d-web/config.js). Si reinicias un túnel temporal y cambia su URL, actualiza la variable y repite el workflow.
4. Prueba el [formulario](https://dfxchristian.github.io/semaforo-adaptativo-3d-web/reporte.html) desde el teléfono. Mantén el puente y el túnel funcionando en la PC durante la presentación.

La fuente de Pages es **Settings → Pages → Source → GitHub Actions**.
