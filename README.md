<p align="center"><img src="logo.svg" alt="Logo de CeVe Pass" width="150"></p>

<h1 align="center">CeVe Pass</h1>
<p align="center"><b>Gestor de contraseñas cifrado y 100 % local para Windows y Android</b><br>
Gratis · Sin cuentas · Sin nube · Hecho por <a href="https://alejandroceve.com">alejandroceve.com</a></p>

<p align="center"><a href="https://github.com/Al0l0/CeVePass-App/releases"><b>⬇️ Descargar</b></a></p>

<p align="center"><img src="capturas/medianoche.png" alt="CeVe Pass en Windows con el tema Medianoche" width="900"></p>

## Funciones

- 🔒 **Todo cifrado en tu equipo:** AES-256-GCM, con clave derivada por PBKDF2-SHA256 (600 000 iteraciones).
- 📴 **Tus datos no salen de tu equipo:** funciona sin conexión y no recopila datos. Internet solo se usa para preguntar a GitHub si hay una versión nueva, y se puede apagar en Ajustes.
- 🔄 **Avisa cuando hay versión nueva:** lo revisa una vez al día y te ofrece la descarga.
- 🎲 **Generador:** contraseñas de 8 a 64 caracteres o frases fáciles de recordar, y las guarda directo en la bóveda.
- 🩺 **Auditoría:** detecta contraseñas débiles, repetidas o con más de un año.
- 🕘 **Copias automáticas:** conserva las últimas 15 versiones cifradas, listas para restaurar.
- 🗑️ **Papelera** de 30 días e historial de las 5 contraseñas anteriores.
- 📋 **Portapapeles cuidado:** se borra solo y no queda en el historial de Windows (Win+V).
- 📥 **Importa desde CSV:** Chrome, Edge, Firefox, Bitwarden, 1Password y otros.
- 🎨 **5 temas y 7 colores**, en español e inglés.

| Claro | Negro (inglés) | Auditoría |
|---|---|---|
| ![Tema claro](capturas/claro.png) | ![Tema negro](capturas/negro.png) | ![Auditoría](capturas/auditoria.png) |

| Bóveda | Generador | Ajustes |
|---|---|---|
| ![Bóveda en Android](capturas/celular-boveda.png) | ![Generador en Android](capturas/celular-generador.png) | ![Ajustes en Android](capturas/celular-ajustes.png) |

## Instalar

| Archivo | Para |
|---|---|
| `CeVePass-…-Windows-Setup.exe` | Windows 10 u 11 de 64 bits, con instalador |
| `CeVePass-…-Windows-portable.zip` | Windows sin instalar: descomprime y abre `ceve_pass.exe` |
| `CeVePass-…-Android.apk` | Android 7 o posterior |

Windows y Android pueden avisar «editor desconocido», porque la app no viene de una tienda. Descárgala solo desde esta página; cada versión publica las sumas SHA-256 de sus archivos.

**Para actualizar**, instala la versión nueva encima, sin desinstalar la anterior. Desde la 1.1.0 la app avisa sola; si tienes la 1.0.2, actualiza una vez a mano.

## Pasar la bóveda entre PC y celular

Tus datos viven en un solo archivo cifrado `.vault`. En la app usa **Ajustes → Exportar copia .vault**, pásalo por USB o por tu nube, e impórtalo en el otro equipo. No hay sincronización automática: al importar en el celular se reemplaza la bóveda que tenía (antes se guarda una copia).

## Importante

- **La contraseña maestra no se puede recuperar.** Si la olvidas, nadie puede abrir tu bóveda.
- **En Android, desinstalar la app borra la bóveda del celular.** Exporta una copia de vez en cuando.
- La app **no se bloquea sola**: usa el botón **Bloquear** o `Ctrl+L`.
