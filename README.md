# Suikoden I y II (PSP) en español

Traducción al español de **Genso Suikoden I&II** (幻想水滸伝I&II, PSP, ULJM05086), el recopilatorio que Konami lanzó solo en Japón en 2006. Incluye los dos juegos completos.

## Qué incluye

- **Suikoden 1:** textos de la traducción al español de foldo para PlayStation, revisados y corregidos, con el contenido exclusivo de esta versión traducido.
- **Suikoden 2:** traducción oficial de Konami para PAL (España), línea por línea, con erratas corregidas.
- Menús, combates, guerras, duelos, minijuegos, galería, pantallas de carga, gráficos con texto, avisos del sistema e iconos de guardado traducidos.
- Se confirma con X y se cancela con círculo.
- Pantalla de nombre con acentos, ñ y símbolos (corazones, estrellas, notas…).

## Cómo aplicarlo

El parche está en **Releases** (archivo `.xdelta`) y se aplica sobre la ISO ya parcheada al inglés (parche t402 / v402).

**ISO base:** `Suikoden-PSP-English-t402.iso`

| | |
|---|---|
| Tamaño | 844955648 bytes |
| MD5 | `5b349a441eb434335ac28a9806408dd9` |
| SHA-1 | `194bdaf5d00dd7d46713d79ecbabfc8adcdcd7cf` |
| CRC32 | `81A7816E` |

**Windows:** abre Delta Patcher o xdelta UI, elige la ISO base como archivo original y el `.xdelta` como parche.

**Línea de comandos:**

```
xdelta3 -d -s "Suikoden-PSP-English-t402.iso" "Suikoden I y II PSP - espanol v1.0.xdelta" "Suikoden I y II PSP - espanol v1.0.iso"
```

**Resultado esperado:** `Suikoden I y II PSP - espanol v1.0.iso`

| | |
|---|---|
| Tamaño | 957941760 bytes |
| MD5 | `a0cb8a8c382031f540e0811625b5ffd6` |
| SHA-1 | `f219802889cd026f02b5537703e9dd3cd7fc3b3b` |
| CRC32 | `A6C732D2` |

Probado en PPSSPP.

## Créditos

- **Traducción y adaptación a PSP:** Darklink09
- **Base:** parche al inglés t402 (v402) de Genso Suikoden I&II para PSP - PALE ABYSS
- **Suikoden 1:** traducción al español de **foldo** (v0.8, [romhacking.net](https://www.romhacking.net/translations/5447/)), basada en el parche de **Pablito's / Vagrant Traducciones**; corrección de los hechizos Clay Guardian y Guardian of Earth por **Pyriel**
- **Suikoden 2:** traducción oficial de **Konami** para PAL (España)

## Aviso

Este repositorio solo contiene el parche. No incluye ni enlaza el juego: necesitas una copia propia. Genso Suikoden I&II © Konami. Proyecto de fans sin fines de lucro y sin relación con Konami.

¿Encontraste un error o un texto que se sale de su cuadro? Abre un *issue* con una captura.
