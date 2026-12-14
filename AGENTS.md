# Regla General Perpetua — Sistema de Diseño LIMEN Seguridad

Este repositorio corresponde a **Limen One** (app unificada de clientes de **Limen Seguridad**).
Seguir siempre el Sistema de Diseño LIMEN:
- **Nombre visible:** `Limen One` (mantener `appId: com.limenseguridad.lima` para compatibilidad OTA).
- **Sin IA embebida:** LIMA IA es un producto separado; no agregar chat, micrófono ni wake-word en Limen One.
- **Geometría:** 2 esquinas cruzadas a 45° (`--cut-lg: 14px` en tarjetas/tiles/modales, `--cut-sm: 9px` en botones/inputs) con **marco cerrado continuo** vía doble polígono (`::before` inset `1.5px` con bisel compensado `13.4px`/`8.4px`; **PROHIBIDO** `border` común con `clip-path` que deja puntas cortadas en L) + **hexágonos** para comandos críticos (Activar, Desactivar, Noche, Bypass). Cero `border-radius` redondeado genérico y cero `alert()`/`prompt()`/`confirm()` nativos.
- **Tipografía:** `'Michroma'` para marca/títulos display y `'Exo 2'` (500–800) para toda la UI y lectura.
- **Paleta:** estrictamente `:root` (`#080b14`, `#0f1520`, `#141c2e`, `#818cf8`, `#4338ca`, `#a5b4fc`, `#ef4444`, `#22c55e`, `#f59e0b`, `#06b6d4`).
- **Íconos y Logos:** Lucide SVG (`stroke-width: 2`), cero emojis genéricos. Logos SIEMPRE en **PNG transparente real (RGBA)** sin fondo cuadrado (nunca JPG con fondo ni `mix-blend-mode`), siempre sobre fondos negros/oscuros (`#05070e` / `--bg`) fieles a la estética LIMEN.
- **Accesibilidad:** tipografía grande, teclas PIN instantáneas (`onpointerdown`) y sonidos piezo agudos.
- **Navegación Android (Atrás):** cerrar primero overlays/modales/módulos abiertos; en la pantalla principal (Home), exigir **doble toque en Atrás** (*"Volvé a presionar atrás para salir"* en ventana de ~2.5s) para salir (`exitApp()`).
- **Seguridad y Privacidad:** PROHIBIDO incluir PINs, contraseñas, correos, cuentas, seriales o datos reales de clientes/admins en placeholders, ejemplos de UI, código fuente o commits; usar SIEMPRE ejemplos genéricos (`1234`, `usuario@ejemplo.com`, `0000`).
- **Compilación:** NUNCA hacer `git push` ni disparar compilación automática sin preguntar primero al usuario si quiere agregar o modificar algo más.
