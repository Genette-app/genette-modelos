# genette-modelos

Copias exactas, sin modificar, de los modelos que descarga la app Genette. No son de Genette: cada uno conserva su licencia: los modelos, Apache-2.0 (ver LICENSE); los diccionarios, la suya, en su carpeta (abajo).

| Archivo aquí | Origen | Revisión |
|---|---|---|
| ppocrv6-small-1/det.onnx | https://huggingface.co/PaddlePaddle/PP-OCRv6_small_det_onnx (inference.onnx) | 28fe5895c24fd108c19eb3e8479f4ab385fbfc62 |
| ppocrv6-small-1/rec.onnx | https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec_onnx (inference.onnx) | b8f84f0b80c529de40b4fbb3544b84fa7233a513 |
| ppocrv6-small-1/rec.yml | https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec_onnx (inference.yml) | b8f84f0b80c529de40b4fbb3544b84fa7233a513 |
| bocadillos-v4s-1/detector.onnx | https://huggingface.co/ogkalu/comic-text-and-bubble-detector (detector-v4-s_int8.onnx) | 16e8a622f91fabc6b5b65c96d32d1183f8843546 |

La app no se fía de este repositorio: comprueba la huella SHA-256 de cada archivo, que lleva dentro. No se reescribe la historia ni se cambian estos archivos: una versión nueva va en una carpeta nueva.

# Diccionarios / Dictionaries

## `dic-es-1`: diccionario de español / Spanish dictionary

- **Fuente / Source:** [Wikcionario en español](https://es.wiktionary.org/), de sus autores / by its contributors. La página de cada palabra, con su historial de autores, está en / Each word's page, with its list of authors, is at `https://es.wiktionary.org/wiki/<lema>`.
- **Extracción / Extraction:** [wiktextract](https://github.com/tatuylonen/wiktextract), [kaikki.org](https://kaikki.org/), 2026-12-17.
- **Licencia / Licence:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (`LICENSE.txt`).
- **Cambios / Changes:** recortado por Genette, hasta 2 acepciones de 160 letras por entrada. / Shortened by Genette to at most 2 senses of 160 characters per entry.

## `dic-en-1`: diccionario de inglés / English dictionary

- **Fuente / Source:** [Open English WordNet](https://en-word.net/) 2026, derivado de / derived from Princeton WordNet.
- **Licencia / Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (`LICENSE.md`) y la licencia de WordNet / and the WordNet licence (`WNDB_License.txt`).
- **Cambios / Changes:** recortado por Genette, hasta 2 acepciones de 160 letras por entrada. / Shortened by Genette to at most 2 senses of 160 characters per entry.

## `dic-pt-1`: diccionario de portugués / Portuguese dictionary

- **Fuente / Source:** [Wikcionário](https://pt.wiktionary.org/), de sus autores / by its contributors. La página de cada palabra, con su historial de autores, está en / Each word's page, with its list of authors, is at `https://pt.wiktionary.org/wiki/<lema>`.
- **Extracción / Extraction:** [wiktextract](https://github.com/tatuylonen/wiktextract), [kaikki.org](https://kaikki.org/), 2026-12-17.
- **Licencia / Licence:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (`LICENSE.txt`).
- **Cambios / Changes:** recortado por Genette, hasta 2 acepciones de 160 letras por entrada. / Shortened by Genette to at most 2 senses of 160 characters per entry.

## `dic-fr-1`: diccionario de francés / French dictionary

- **Fuente / Source:** [Wiktionnaire](https://fr.wiktionary.org/), de sus autores / by its contributors. La página de cada palabra, con su historial de autores, está en / Each word's page, with its list of authors, is at `https://fr.wiktionary.org/wiki/<lema>`.
- **Extracción / Extraction:** [wiktextract](https://github.com/tatuylonen/wiktextract), [kaikki.org](https://kaikki.org/), 2026-12-21.
- **Licencia / Licence:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (`LICENSE.txt`).
- **Cambios / Changes:** recortado por Genette, hasta 2 acepciones de 160 letras por entrada. / Shortened by Genette to at most 2 senses of 160 characters per entry.

## `dic-it-1`: diccionario de italiano / Italian dictionary

- **Fuente / Source:** [Wikizionario](https://it.wiktionary.org/), de sus autores / by its contributors. La página de cada palabra, con su historial de autores, está en / Each word's page, with its list of authors, is at `https://it.wiktionary.org/wiki/<lema>`.
- **Extracción / Extraction:** [wiktextract](https://github.com/tatuylonen/wiktextract), [kaikki.org](https://kaikki.org/), 2026-12-21.
- **Licencia / Licence:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (`LICENSE.txt`).
- **Cambios / Changes:** recortado por Genette, hasta 2 acepciones de 160 letras por entrada. / Shortened by Genette to at most 2 senses of 160 characters per entry.

## Formato / Format

SQLite comprimido con gzip. Los tamaños y las huellas SHA-256 están en el `.json` de cada carpeta. / Gzipped SQLite. Sizes and SHA-256 hashes are in each folder's `.json` file.

Genette no está afiliada a Wikimedia, a Princeton University ni al equipo de Open English WordNet, y ninguno la respalda. / Genette is not affiliated with or endorsed by Wikimedia, Princeton University or the Open English WordNet team.
