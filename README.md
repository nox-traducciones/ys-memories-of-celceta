# Ys: Memories of Celceta en español

Traducción fan al español neutro de *Ys: Memories of Celceta*, basada en la versión oficial en inglés, para Steam (Windows, Linux y Steam Deck), con la terminología de la traducción oficial de *Ys Origin*.
Las imágenes con texto (nombres de zonas y jefes, etiquetas de los menús y tutoriales) permanecen, por ahora, en inglés.

> Proyecto de fans, sin relación con Nihon Falcom ni con XSEED Games. **No incluye el juego**: el instalador arma la traducción a partir de tu propia copia.

## Instalar

<!-- loc:install -->
**Requisitos:**

- Copia propia del juego en Steam, con el idioma configurado en inglés.
- **Python 3.8 o superior** (ya incluido en Linux y Steam Deck; en Windows descárgalo de [python.org](https://www.python.org/downloads/) marcando **Add python.exe to PATH**).

**Windows:**

1. Descarga `Celceta-ESP-…-windows.zip` de la [última versión](https://github.com/nox-traducciones/ys-memories-of-celceta/releases/latest).
2. Descomprímelo dentro de la carpeta del juego, junto a `lang` y `Ysc_dx11.exe`.
3. Entra en `Celceta-ESP` y haz doble clic en `install.bat`.
4. Abre el juego con el idioma en **English** para verlo en español.

- Para abrir la carpeta en Steam: clic derecho en el juego > **Administrar** > **Explorar archivos locales**. Si lo descomprimes en otro lugar, el instalador intenta ubicar tu biblioteca de Steam.

<details>
<summary>Linux y Steam Deck</summary>

1. Descarga `Celceta-ESP-…-linux.tar.gz` de la [última versión](https://github.com/nox-traducciones/ys-memories-of-celceta/releases/latest).
2. Descomprímelo dentro de la carpeta del juego, junto a `lang`.
3. Entra en `Celceta-ESP` y ejecuta `install.sh`.
4. Abre el juego con el idioma en **English** para verlo en español.

- En Steam Deck (modo escritorio): clic derecho en `install.sh` > **Ejecutar en terminal**.

</details>

<details>
<summary>Desinstalar y actualizaciones</summary>

- No borres `Celceta-ESP/backup/`: ahí se guardan los archivos originales.
- Para desinstalar, ejecuta `uninstall.bat` (Windows) o `uninstall.sh` (Linux).
- Si algo quedó mal, en Steam ve a **Propiedades** > **Archivos instalados** > **Verificar integridad de los archivos del juego**.
- Si Steam actualiza el juego, vuelve a ejecutar el instalador (si los archivos cambiaron, te avisará antes de seguir).

</details>
<!-- /loc:install -->

## Avance

<!-- loc:progress -->
| Sección | Líneas | Traducidas | Avance |
|---|---:|---:|---:|
| Interfaz | 757 | 757 | 100,0 % |
| Objetos y equipo | 1.381 | 1.381 | 100,0 % |
| Criaturas | 338 | 338 | 100,0 % |
| Lugares | 237 | 237 | 100,0 % |
| Historia | 14.602 | 14.602 | 100,0 % |
| Secundarias | 779 | 779 | 100,0 % |

**Propio de este juego**

| Sección | Líneas | Traducidas | Avance |
|---|---:|---:|---:|
| Personajes y PNJ | 929 | 929 | 100,0 % |
<!-- /loc:progress -->

## Documentación

<!-- loc:docs -->
Localización: [Glosario](GLOSSARY.md) · [Personajes](characters/) · [Estilo](STYLE.md) · [Decisiones](DECISIONS.md)\
Desarrollo: [Plan](PLAN.md) · [Técnica](TECH.md) · [Herramientas](tools/README.md) · [Pendientes](PENDING.md)
<!-- /loc:docs -->

## Problemas frecuentes

- **«No encuentro el juego»**: indica la ruta a mano desde una terminal en la carpeta `Celceta-ESP`: `install.bat --game "RUTA"` (Windows) o `./install.sh --game "RUTA"` (Linux).
- **«Hace falta Python»**: instálalo como dice arriba y vuelve a ejecutar el instalador.
- **Windows muestra un aviso de seguridad** al ejecutar el `.bat`: es normal con archivos descargados; el código está en este repositorio.
- **Un texto raro, cortado o con un error**: dinos dónde pasó, sin spoilers, en [Issues](https://github.com/nox-traducciones/ys-memories-of-celceta/issues).

Licencias: [LICENSE.md](LICENSE.md).
