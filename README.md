# Plugins de Edita

Catálogo de plugins de [Edita](https://github.com/alktrip/edita), el editor para Linux y macOS inspirado en Notepad++.

Este repositorio está separado de la aplicación por tres motivos:

- Los plugins tienen su propio ritmo: una versión nueva de un plugin no obliga a publicar una versión de Edita, y al revés.
- La compilación de los plugins no pesa en la CI de la aplicación. Es para Linux (x86_64 y arm64) y macOS (Intel y Apple Silicon).
- Los binarios se publican en los *Releases* de este repositorio, no en git, así que el historial de la aplicación no crece con cada paquete.

## Cómo funciona

1. Cada plugin tiene una **receta** (`recipes/<carpeta>/recipe.json`). La receta indica:
   - la etiqueta original publicada por el autor, con su SHA-256;
   - los parches y los archivos propios (*overlay*) del port;
   - los requisitos de compilación.

   No hay forks ni binarios hechos a mano: la receta es la fuente de verdad. El formato está en [docs/plugins.md](https://github.com/alktrip/edita/blob/main/docs/plugins.md) de Edita.
2. La **CI** compila cada receta para cada plataforma y publica un `.zip` por plugin y plataforma. También genera la **lista de plugins**, firmada, con el formato de `nppPluginList.json` de Notepad++.
3. El **administrador de plugins** de Edita descarga la lista y comprueba la firma. Al instalar un plugin:
   - descarga el binario y comprueba su SHA-256;
   - si no hay binario para la plataforma del equipo, compila la receta en local, como hasta ahora.

Cada plugin conserva la licencia de su autor. Los parches y los *overlays* de una receta tienen la licencia del plugin que modifican, y el resto del repositorio (recetas, scripts, auditoría), la de Edita (GPL v3 o posterior). Cada paquete lleva la licencia del plugin junto al `.so` (`license-files` en la receta). Como el código original y el port son públicos, el binario cumple con la obligación de ofrecer el código correspondiente.

## Contenido

| Carpeta | Qué hay |
|---|---|
| [`audit/`](audit/) | **Auditoría de la lista oficial de N++** (225 plugins): qué se puede compilar para Edita, qué hay que portar, qué no se puede traer y por qué. Incluye las herramientas para repetirla |
| [`recipes/`](recipes/) | Las recetas, una carpeta por plugin |
| [`scripts/build-all.sh`](scripts/build-all.sh) | Compila y prueba las recetas con Edita: `scripts/build-all.sh ruta/a/edita salida/` |
| [`scripts/catalog.py`](scripts/catalog.py) | Genera la lista de plugins, la firma y la verifica |
| [`keys/catalog.pub`](keys/catalog.pub) | La clave pública con la que se firma la lista |
| [`.github/workflows/catalog.yml`](.github/workflows/catalog.yml) | Compila, prueba y publica el catálogo |

## El catálogo publicado

La CI compila las recetas para **Linux x86_64** (en Ubuntu 22.04) y **Linux arm64** (en Ubuntu 24.04 ARM) con el AppImage de Edita en desarrollo de cada arquitectura. Así los binarios usan el mismo Qt (6.8) y la misma glibc que ese AppImage (2.35 en x86_64, 2.39 en arm64). Los de **macOS** (Intel en `macos-15-intel` y Apple Silicon en `macos-15`) se compilan con el `.dmg` de Edita en desarrollo, para macOS 12 o posterior. Si algo cambió respecto al último catálogo, publica un *release* `catalog-<fecha>.<n>` con:

- un `.zip` por plugin y su `.sha256`; los de arm64 llevan `-linux-aarch64` en el nombre;
- `recipes.zip`, con todas las recetas (las mismas para las dos arquitecturas);
- `plugins.json`, la lista de x86_64, con el formato de `nppPluginList.json` de Notepad++, y `plugins-linux-aarch64.json`, la de arm64;
- `plugins-darwin-x86_64.json` y `plugins-darwin-aarch64.json`, las de macOS, con sus paquetes `-darwin-…`;
- la firma de cada lista (`.minisig`);
- los dos AppImage y el `.dmg` con los que se compiló.

Las últimas listas están siempre en <https://github.com/alktrip/edita-plugins/releases/latest/download/plugins.json> y <https://github.com/alktrip/edita-plugins/releases/latest/download/plugins-linux-aarch64.json>. Edita pide la de su arquitectura; si no la encuentra (un catálogo anterior), usa `plugins.json` y compila los plugins en el equipo. El formato está en [la fase 55 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase55.md), y las listas por arquitectura, en [la fase 92](https://github.com/alktrip/edita/blob/main/docs/fase92.md).

**Comprobar la firma** (Ed25519, formato [minisign](https://jedisct1.github.io/minisign/)):

```sh
minisign -Vm plugins.json -p keys/catalog.pub
# o, sin minisign:
python3 scripts/catalog.py verify --public keys/catalog.pub plugins.json
```

**Comprobar un binario.** Los paquetes son reproducibles. Cada *release* incluye los AppImage de Edita con los que se compiló. Con el de su arquitectura y el mismo entorno que la CI (GCC 12, `CC=gcc-12 CXX=g++-12`, en Ubuntu 22.04 para x86_64 o 24.04 para arm64), `scripts/build-all.sh Edita-*.AppImage salida/` da los mismos SHA-256 que la lista. Se comprobó con dos compilaciones de la CI en máquinas distintas. Sin FUSE, hay que ejecutarlo con `APPIMAGE_EXTRACT_AND_RUN=1`.

**Licencias.** La capa de compatibilidad de Edita va dentro de cada `.so` y es GPL-3.0-or-later. Por eso solo se publican binarios de plugins con una licencia compatible con la GPL-3. Los demás se listan igual, y el administrador de plugins los compila en el equipo del usuario a partir de su receta.

## Recetas

Todas compilan el código de la etiqueta que publicó el autor, sin cambios salvo los parches indicados, y pasan su prueba (`check` en la receta) con `edita --check-plugin`.

| Plugin | Versión | Licencia | Qué hace | Parches |
|---|---|---|---|---|
| [Reverse Lines](recipes/qkNppReverseLines/) | 1.0.0.0 | GPL-3.0-or-later | Invierte el orden de las líneas | 1 línea: el NUL de `SCI_GETSELTEXT` (Scintilla 5); el original escribe un byte fuera de su búfer |
| [NppPluginOpenHost](recipes/NppPluginOpenHost/) | 1.1 | Apache-2.0 | Abre el archivo hosts | 1 línea: `/etc/hosts` en vez del de Windows |
| [Select 'N' Launch](recipes/selectNLaunch/) | 2.2 | GPL-2.0-or-later | Abre la selección con la aplicación asociada a una extensión | — |
| [Simplify JSON](recipes/SimplifyJson/) | 1.0.1 | GPL-2.0-only | Escapa, desescapa, da formato y minifica JSON | 3 líneas: el NUL de `SCI_GETSELTEXT`; el original pierde el último carácter de la selección |
| [TidyText](recipes/TidyText/) | 1.2.0 | GPL-2.0-or-later | Resalta y repara caracteres invisibles y mojibake | 2 líneas: el NUL de `SCI_GETSELTEXT`, al enviar la selección a un asistente |
| [Auto Detect Indention](recipes/nppAutoDetectIndent/) | 2.3 | GPL-3.0-or-later | Ajusta la sangría a la de cada documento | — (su submódulo, la plantilla de N++, va como `extra-sources`) |
| [SQL Column Highlighter](recipes/SqlColumnHighlighter/) | 1.0.4 | MIT | Resalta las columnas y valores de un `INSERT` | — (como el original, escribe un registro de diagnóstico en la carpeta temporal) |
| [MIME Tools](recipes/mimeTools/) | 3.2 | GPL-3.0-or-later | Base64, quoted-printable, URL y SAML | — (antes venía con Edita) |
| [XML Tools](recipes/XMLTools/) | 3.1.1.13 | GPL-3.0-or-later | Comprobar, validar, formatear y linealizar XML; XPath; XSLT | 1 línea (`tolower` con GCC); su interfaz es un port a Qt sobre `edita_plugin.h`, con libxml2 2.13 y libxslt 1.1 (dentro del plugin, estáticas: no depende de las de la distribución) donde el original usa MSXML (antes venía con Edita) |
| [SelectQuotedText](recipes/SelectQuotedText/) | 1.1.0 | GPL-2.0-or-later | Selecciona el texto entre comillas alrededor del cursor | — |
| [Indent By Fold](recipes/IndentByFold/) | 0.7.3 | GPL-2.0-or-later | Sangra el código según su plegado | — (el overlay trae el `version_git.h` que genera su script de Windows) |
| [NppStripIpAndHost](recipes/NppStripIpAndHost/) | 1.0.0 | GPL-2.0-or-later | Enmascara direcciones IP y nombres de host | — |
| [ElasticTabstops](recipes/ElasticTabstops/) | 1.5.0 | GPL-2.0-or-later | Tabulaciones elásticas; convierte entre tabulaciones y espacios | — |
| [MZC8051](recipes/MZC8051/) | 0.0.1 | GPL-3.0-or-later | Compila C para 8051 con el compilador MZC8051 | 3 líneas: cancelar un diálogo de archivos cerraba el editor (dos fuentes pasan de GBK a UTF-8 con `recode`) |
| [Datamodder SQL Formatter](recipes/FormatSQL/) | 1.3.2.18 | MIT | Da formato a SQL en varios dialectos, o lo minifica | 1 línea: `<stddef.h>` para `ptrdiff_t` (el `<string>` de MSVC lo trae) |
| [NppCrossCheck](recipes/NppCrossCheck/) | 1.3.0.0 | GPL-2.0-or-later | Compara dos listas | 1 línea: `std::ifstream` con `std::filesystem::path` (con `wchar_t*` es de MSVC) |
| [Pork to Sausage](recipes/pork2sausage/) | 2.6 | GPL-2.0-or-later | Transforma la selección con un programa externo | 1 línea: la misma; su `.ini` va en el paquete con el nombre que busca (`package-files`) |
| [HLASM Lexer](recipes/HLASMLexer/) | 1.1.1 | Apache-2.0 | Colorea HLASM (ensamblador de IBM para mainframe); plugin de lexer: añade el lenguaje | — (el overlay genera el XML incrustado, como su `build.sh`) |
| [OCaml Lexer](recipes/OCamlLexer/) | 1.0.0 | Apache-2.0 | Colorea OCaml y marca los avisos de `olint`; plugin de lexer | 1 línea: quita su registro de depuración en `C:\dev`, que en Linux sería un archivo en la carpeta actual |
| [JSON Viewer](recipes/NPPJSONViewer/) | 2.2.0.0 | MIT | Panel con el árbol del JSON y buscador; formatear, comprimir, ordenar por clave y validar | 3 líneas: sus dos mensajes de error sin `std::format`, que GCC 12 no tiene, y `<sstream>`, que en macOS no llega de forma indirecta; rapidjson y la plantilla de N++ (sus submódulos) van como `extra-sources`; C++20 |
| [Npp Converter](recipes/NppConverter/) | 4.7 | GPL-3.0-or-later | ASCII ↔ hexadecimal y un panel que muestra un valor en ASCII, decimal, hexadecimal, binario y octal | — |
| [NppExport](recipes/NppExport/) | 0.4.0 | GPL-2.0-only | Exporta la selección o el documento, con su resaltado, a RTF o HTML, en un archivo o en el portapapeles | 2 líneas: la letra base del RTF, que quedaba sin valor, y las cursivas, que se perdían |

### Plugins propios de Edita

No vienen de Notepad++: se escribieron para Edita. Su código está en el repositorio de Edita, con sus pruebas, y la receta lo descarga de un commit. No van en los paquetes de Edita.

| Plugin | Versión | Licencia | Qué hace |
|---|---|---|---|
| [FTP and SFTP](recipes/EditaFTP/) | 1.0.0 | GPL-3.0-or-later | Lo que NppFTP: servidores por SFTP, FTP, FTPES o FTPS; abrir con doble clic y subir al guardar. Usa `ssh`/`sftp` y `curl` del sistema ([fase 90 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase90.md)) |

Los tres parches de `SCI_GETSELTEXT` corrigen fallos que también tienen en Notepad++: en la Scintilla actual (la serie 5, la de Notepad++ y la de Edita), el valor que devuelve no cuenta el NUL final, pero sí lo escribe. Los plugins se escribieron con la regla anterior.

NppExport tampoco tiene binario: su código no trae licencia, y el proyecto de SourceForge del que viene la declara «GPLv2», sin «o posterior», incompatible con la capa de compatibilidad (GPL-3 o posterior) dentro del `.so`. Se compila en el equipo del usuario.

Simplify JSON no tiene binario, y se compila en el equipo del usuario. Se publica como «GPLv2» sin «o posterior», pero incluye los archivos de la interfaz de Notepad++, que son GPL-3 o posterior: su autor creyó que la plantilla de N++ era GPLv2. Si aclara la licencia, pasa a binario.

## Estado

| Paso | Estado |
|---|---|
| Auditoría del catálogo de N++ | ✅ [audit/](audit/) |
| Capa de compatibilidad v2, parte 1: Unicode y Win32 sin ventanas | ✅ [fase 51 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase51.md): de 3 a 7 plugins que compilan; ahora el bloqueo son las ventanas |
| Capa de compatibilidad v2, parte 2: ventanas, plantilla de N++ y paneles acoplables | ✅ [fase 52 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase52.md): compilan 11 plugins (8 que Edita no tiene) y otros 6 salvo la interfaz |
| Capa de compatibilidad v2, parte 3: diálogos, menús y cadenas de los `.rc` | ✅ [fase 53 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase53.md): compilan 12 plugins con su interfaz (9 que Edita no tiene) y otros 6 salvo la interfaz |
| Capa de compatibilidad v2, parte 4: controles comunes, bucles de mensajes y dibujo | ✅ [fase 58 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase58.md) |
| Recetas del primer lote y su prueba (`--build-recipe`, `--check-plugin`) | ✅ [fase 54 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase54.md): los 7 plugins de la clase A con una licencia que permite redistribuirlos |
| CI: compilar las recetas y publicar la lista firmada (Linux x86_64) | ✅ [fase 55 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase55.md): 6 plugins con binario y Simplify JSON como receta |
| Edita: descargar la lista remota, verificar la firma e instalar los binarios | ✅ [fase 56 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase56.md): sin volver a listas anteriores, y con la receta si el binario no sirve en el equipo |
| Mudar las recetas de MIME Tools y XML Tools desde el repositorio de Edita | ✅ [fase 59 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase59.md) |
| Ocho plugins más, con lo que cada uno necesitaba (SysLink, ATL, eventos con nombre, `recode`, `package-files`) | ✅ [fase 60 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase60.md): 17 recetas |
| Plugins de lexer (los lenguajes «externos» de N++) | ✅ [fase 63 de Edita](https://github.com/alktrip/edita/blob/main/docs/fase63.md): 19 recetas |
| Siguientes lotes: los plugins de la clase B1, según avance la capa | Pendiente |
