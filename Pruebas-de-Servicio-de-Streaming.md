## Método POST
### Save
#### Guardar archivo mp3
```bash
curl --location --request POST 'http://localhost:4000/streaming/save?album=albumPrueba' \
--form 'archivo=@"/C:/Users/parke/Downloads/look.mp3"'
```
#### Guardar archivo jpg
```bash
curl --location --request POST 'http://localhost:4000/streaming/save?album=albumPrueba' \
--form 'archivo=@"/C:/Users/parke/Pictures/gulag.meme.jpg"'
```
#### Guardar sin archivo
```bash
curl --location --request POST 'http://localhost:4000/streaming/save?album=albumPrueba' \
--form '=@"/path/to/file"'
```bash
## Métodos GET
### Streaming
#### Transmitir archivo valido
```bash
curl --location --request GET 'http://localhost:4000/streaming/streaming?address=albumPrueba/look.mp3'
```
#### Transmitir archivo no existente
```bash
curl --location --request GET 'http://localhost:4000/streaming/streaming?address=albumPrueba/aaa.mp3'
```
### View
#### Mostrar imagen valida
```bash
curl --location --request GET 'http://localhost:8083/file/view?path=albumPrueba/gulag.meme&type=.jpg'
```bash

#### Ver imagen no existente
```bash
curl --location --request GET 'http://localhost:8083/file/view?path=imagenPrueba&type=.jpg'
```