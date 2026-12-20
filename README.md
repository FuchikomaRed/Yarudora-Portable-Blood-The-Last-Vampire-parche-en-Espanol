# Blood the Last Vampire (Yarudora Portable) — Traducción al español

Traducción no oficial al español de **Yarudora Portable: Blood the Last Vampire** (PSP, UCJS-10025, Japón).

Versión del parche: **v1.0** · Fecha: 2026-12-19

![Antes y después](capturas/comparativa.png)

## Qué incluye

- Guion completo: todas las escenas, rutas y finales, con los nombres de los personajes.
- Menús, opciones, pantalla de partidas, avisos del «Memory Stick» y mensajes del sistema.
- Diagrama de rutas (FLOW CHART), lista de finales, galería de personajes, lista de música y vídeos.
- Créditos con todos los nombres en letras latinas.
- Textos gráficos redibujados con tildes, ñ y signos ¿ ¡:
  - menú del título y «PULSA START»;
  - cabeceras y botones;
  - barra de «NIVEL DE SANGRE»;
  - pantalla de fin, miniaturas de partida y pantallas de carga.
- La opción **TEXTO** (subtítulos) viene **activada por defecto**.

## Qué necesitas

- Tu propia copia del juego. No se incluye.
- Una imagen que coincida con la versión Redump:

| Archivo | Tamaño | SHA-1 | CRC32 |
|---|---|---|---|
| Yarudora Portable - Blood the Last Vampire (Japan).iso | 1.457.455.104 B | `0f2db5901f12ff109922d24182e83aea6004c329` | `CD391C9C` |

- También sirve el **CHD** de esa misma imagen: el aplicador lo lee directamente, sin programas externos.

Resultado:

| Archivo | SHA-1 | CRC32 |
|---|---|---|
| Blood the Last Vampire (ES) v1.0.iso | `3d5babb73322d0cdef8d021c1a6cd58eb583ea1e` | `C53CCBD7` |

## Instalación

### Windows

1. Descarga y descomprime el último archivo de [Releases](../../releases).
2. Copia tu `.iso` o `.chd` del juego en la carpeta `parche`.
3. Haz doble clic en **`Aplicar_en_Windows.bat`**.
4. Se creará `Blood the Last Vampire (ES) v1.0.iso` en la misma carpeta.

Necesitas Python 3. Si no lo tienes, el script te dirá cómo instalarlo.

*Alternativa manual (solo con ISO):* abre [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher), elige tu ISO original y el archivo `.bps`, y pulsa *Apply patch*.

### macOS

1. Descarga y descomprime el último archivo de [Releases](../../releases).
2. Copia tu `.iso` o `.chd` del juego en la carpeta `parche`.
3. Haz doble clic en **`Aplicar_en_Mac.command`**.
   - Si macOS lo bloquea: clic derecho → *Abrir* → *Abrir*.
   - Si no tienes Python 3, el script te indicará cómo instalarlo.
4. Se creará `Blood the Last Vampire (ES) v1.0.iso`.

*Alternativa en Terminal:*

```bash
python3 aplicar_traduccion.py "/ruta/completa/a/Yarudora Portable - Blood the Last Vampire (Japan).iso"
```

### Linux

```bash
python3 aplicar_traduccion.py "/ruta/completa/a/Yarudora Portable - Blood the Last Vampire (Japan).chd"
```

El aplicador comprueba el original, aplica el parche y verifica el resultado. Nunca modifica tu imagen original ni sobrescribe un resultado anterior.

## Cómo jugar

- Probado en **RetroArch + núcleo PPSSPP** y en el banco de pruebas del proyecto (PPSSPP).
- Carga `Blood the Last Vampire (ES) v1.0.iso`.
- Las partidas guardadas con la versión japonesa funcionan. La descripción que muestra la PSP en su gestor de partidas sigue en japonés (lo explica la tabla de abajo).

## Decisiones de traducción

| Elemento | Decisión | Motivo |
|---|---|---|
| Título «BLOOD THE LAST VAMPIRE» | Se mantiene en inglés | Decisión del proyecto |
| Logotipo やるドラ ポータブル | Se mantiene | Es un logotipo |
| Saya, David y demás nombres de la saga | Nombres occidentales oficiales | Preferencia del proyecto |
| 音無小夜 | Saya Otonashi | Nombre completo aprobado |
| ママ | Madame | Aprobado por el proyecto |
| PRESENTS / ENDING LIST / MOVIE | EXTRAS / LISTA DE FINALES / VÍDEOS | Interfaz traducida |
| BLOOD LEVEL | NIVEL DE SANGRE | Interfaz traducida |
| Créditos | Nombres en letras latinas, cargos en español | La fuente del juego no puede mostrar a la vez japonés y español |
| Descripción de la partida en el gestor de la PSP | Se mantiene en japonés | La muestra el sistema con su propia fuente |
| «TOKYO 1964» en el vídeo de introducción | Se mantiene | Texto incrustado en el vídeo, comprensible tal cual |
| «B.S.S.», «BGM 01…» | Se mantienen | Abreviaturas y numeración ya legibles |
| Anotaciones de los bocetos de la galería | Se mantienen | Forman parte de las ilustraciones |

Glosario completo: [`docs/glosario_v1.0.csv`](docs/glosario_v1.0.csv) · Criterios: [`docs/decisiones_de_traduccion.md`](docs/decisiones_de_traduccion.md) · Fichas de estilo: [`docs/criterios_de_estilo.md`](docs/criterios_de_estilo.md)

## Problemas conocidos

- La opción **WEB OFICIAL** intenta conectar con una web que ya no existe: es normal que falle.
- Si cargas una partida o un estado de RetroArch creados con la versión japonesa, la opción TEXTO queda como estuviera guardada. Actívala en **OPCIONES → TEXTO → SÍ**.

## Cómo reportar un fallo

Abre un issue con la plantilla de [`docs/reportar_fallo.md`](docs/reportar_fallo.md) e incluye:

- versión del parche y emulador o consola, con versión y núcleo;
- dónde ocurre: ruta, escena, pantalla, qué estabas haciendo;
- qué esperabas y qué viste: texto cortado, sin traducir, errata, cuelgue…;
- captura de pantalla y, si puedes, partida guardada o estado de RetroArch justo antes del fallo;
- si es un cuelgue: ¿ocurre también con el juego original?

Erratas y sugerencias de estilo también son bienvenidas.

## Uso de herramientas de IA

Este proyecto se ha hecho con ayuda de **Claude, de Anthropic**. Se ha usado para la traducción, el análisis técnico del juego, la creación de las herramientas (fuente, inserción de textos, gráficos, parche y aplicador) y las pruebas automáticas en emulador. FuchikomaRed ha revisado y probado el resultado.

## Créditos

- Traducción, herramientas y pruebas: FuchikomaRed
- Fuentes usadas en los gráficos: Liberation Sans / Liberation Sans Narrow / Liberation Serif (SIL OFL 1.1) y DejaVu Sans / DejaVu Serif (licencia Bitstream Vera / DejaVu).
- Emulación para las pruebas: PPSSPP (núcleo libretro).

## Aviso legal

Proyecto de aficionados sin ánimo de lucro, no afiliado a Sony Interactive Entertainment, Production I.G ni a los titulares de *Blood the Last Vampire*. No se distribuye ningún contenido con derechos de autor: solo diferencias binarias. Necesitas tu propia copia legal del juego.

Licencia MIT para el parche y las herramientas ([`LICENSE`](LICENSE)); no cubre el juego.

## Historial de versiones

Ver [`CHANGELOG.md`](CHANGELOG.md).
