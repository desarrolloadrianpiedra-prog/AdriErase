# AdriErase

**Desinstalación avanzada, limpieza controlada y mantenimiento integral para Windows 10 y Windows 11 (x64).**

Desarrollado por **Ing. Adrián Piedra Valverde** — Todos los derechos reservados (2026).

---

## Descargar AdriErase v3.1.1 (x64)

Descarga la edición que mejor se adapte a tu equipo desde la sección **[Releases](../../releases/latest)**:

| Edición | Archivo | Tamaño aprox. | ¿Cuál elegir? |
|---|---|---:|---|
| **Instalador Standalone (Recomendado)** | `AdriErase_Setup_x64_Standalone.msi` | ~50 MB | Incluye todo lo necesario. Funciona en cualquier Windows 10/11 (64 bits) sin instalar `.NET 10`. |
| **Edición Portable (USB)** | `AdriErase_v3.1.1_Portable_x64.zip` | ~58 MB | Un solo ejecutable sin instalación. Guarda datos y respaldos en `.\Data\`, ideal para técnicos y memorias USB. |
| **Instalador Lite** | `AdriErase_Setup_x64_Lite.msi` | ~1,8 MB | Versión ultraligera para equipos que ya tienen `.NET 10 Desktop Runtime (x64)`. |

> **Verificación de integridad:** Cada lanzamiento incluye `SHA256SUMS.txt`. Puedes comprobar tu descarga en PowerShell con `Get-FileHash <archivo> -Algorithm SHA256`.

> **Aviso de Windows SmartScreen:** Al ser un proyecto independiente aún sin certificado comercial Authenticode, Windows puede mostrar *"Windows protegió su PC"*. Haz clic en **Más información → Ejecutar de todas formas**.

---

## Características principales

- **Panel principal e información del equipo**: programas instalados, espacio ocupado, temporales detectados, sensores gráficos de espacio en disco y salud/vida útil de batería (en portátiles), estado de Restaurar sistema y ficha de hardware (Windows, CPU, placa base, BIOS, GPU, RAM y tiempo encendido).
- **Desinstalador avanzado + Limpieza profunda**: inventario Win32, MSI y Microsoft Store, exportación CSV/TXT, punto de restauración previo y limpieza de residuos clasificados por confianza (Alta / Media / Baja) con respaldo automático.
- **Desinstalar desde carpeta**: selecciona la carpeta de cualquier aplicación para localizar carpetas huérfanas y claves del Registro asociadas y borrarlas en lote con respaldo previo.
- **Limpieza de Windows + `C:\Windows\Installer`**: temporales, papelera, cachés por navegador (Chrome, Edge, Firefox, Brave), Windows Update seguro y escáner fail-safe de `.msi`/`.msp` huérfanos en `C:\Windows\Installer`.
- **Analizador rápido de espacio en disco**: recorrido paralelo ultrarrápido para detectar qué carpetas o archivos ocupan más espacio.
- **Salud de Disco (SMART / NVMe) y RAM**: estado, temperatura, desgaste/vida útil, horas de encendido, módulos DIMM y acceso al Diagnóstico de memoria de Windows (`mdsched`).
- **Reparación de Windows**: consola en vivo para `SFC /scannow`, `DISM` (`CheckHealth`/`ScanHealth`/`RestoreHealth`), limpieza segura de `WinSxS` (`StartComponentCleanup`) y `CHKDSK /scan` en línea.
- **Red, Wi-Fi y Bluetooth**: diagnóstico de adaptadores reales, detección de cuellos de botella, mejora TCP (`Auto-Tuning`/`RSS`), reparación `DNS`/`IP`/`Winsock`, **Prueba de velocidad** (Cloudflare Speed), gestión de perfiles y claves Wi-Fi, y reinicio del servicio Bluetooth (`bthserv`).
- **Administrador de inicio, Servicios y Procesos**: control reversible de inicio, protección de procesos/servicios críticos y detector de archivos bloqueados (**Windows Restart Manager**).
- **Protección, recuperación y auditoría**: gestión de Restaurar sistema, Centro de recuperación (respaldo y restauración de archivos y claves `.reg`), Modo simulación sin borrado e historial en SQLite exportable a CSV/TXT.

---

## Requisitos
- **Sistema operativo:** Windows 10 o Windows 11 de 64 bits (x64).
- **Privilegios:** Se ejecuta con privilegios mínimos y solicita elevación UAC solo cuando una operación administrativa lo requiere.

## Reportar errores o sugerencias
Usa la pestaña **[Issues](../../issues)** de este repositorio para reportar cualquier problema o proponer mejoras.
