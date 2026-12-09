# Regla General Perpetua — Sistema de Diseño LIMEN Seguridad

Este repositorio corresponde a **Limen One** (app unificada de clientes de **Limen Seguridad**).
Seguir siempre el Sistema de Diseño LIMEN:
- **Nombre visible:** `Limen One` (mantener `appId: com.limenseguridad.lima` para compatibilidad OTA).
- **Sin IA embebida:** LIMA IA es un producto separado; no agregar chat, micrófono ni wake-word en Limen One.
- **Geometría:** 2 esquinas cruzadas a 45° (`--cut-lg: 14px` en tarjetas/tiles/modales, `--cut-sm: 10px` en botones/inputs) + **hexágonos** para comandos críticos (Activar, Desactivar, Noche, Bypass). Cero `border-radius` redondeado genérico.
- **Tipografía:** `'Michroma'` para marca/títulos display y `'Exo 2'` (500–800) para toda la UI y lectura.
- **Paleta:** estrictamente `:root` (`#080b14`, `#0f1520`, `#141c2e`, `#818cf8`, `#4338ca`, `#a5b4fc`, `#ef4444`, `#22c55e`, `#f59e0b`, `#06b6d4`).
- **Íconos:** Lucide SVG (`stroke-width: 2`), cero emojis genéricos.
- **Accesibilidad:** tipografía grande, teclas PIN instantáneas (`onpointerdown`) y sonidos piezo agudos.
