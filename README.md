<!--
Créditos: Resteves H y Claude (Anthropic).
-->

# Barro & Galera

App web gratuita, de una sola página, para galeras de tabique y fleteros de la comunidad de El Castillo.

* **Hornada:** costo por millar bueno, merma, margen, punto de equilibrio y tabique en patio.
* **Fletes:** viajes, gastos del camión y composturas, con resumen semanal y mensual.
* **Tarjeta:** tarjeta de presentación lista para compartir o imprimir (PNG a 300 dpi).
* **Respaldo:** los datos viven solo en el teléfono; el respaldo se comparte o se guarda como archivo o texto, con papelera de recuperación.

## Seguridad
* Funciona sin internet: no carga recursos externos y la política de seguridad (CSP) bloquea cualquier conexión.
* No pide cuentas, ni permisos, ni guarda datos en servidores.
* Cálculos de dinero en centavos enteros y millares en piezas enteras.

## Publicación
| Destino | Qué se sube |
| :--- | :--- |
| GitHub | Todo el contenido de esta carpeta |
| Cloudflare Pages | Esta carpeta como directorio de salida (sin paso de compilación) |

El archivo `_headers` agrega las cabeceras de seguridad en Cloudflare Pages (`frame-ancestors 'none'`, `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`). GitHub Pages lo ignora.

## Licencias y versión
* Versión **1.8** · historial completo en [CHANGELOG.md](CHANGELOG.md)
* Detalles de autoría y licencia de la fuente Bevan (SIL OFL 1.1) en [LICENCIAS.md](LICENCIAS.md) y [OFL_Bevan.txt](OFL_Bevan.txt)

---
<sub>Registro interno: WEB-0001</sub>
