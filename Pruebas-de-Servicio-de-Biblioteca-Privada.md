## Métodos POST
### UploadGenre
#### Registrar genero
```bash
curl --location --request POST 'http://localhost:4000/privatelibrary/UploadGenre' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Id": "",
                "Name": "Genero Prueba"
            }'
```
### UploadAlbum
#### Registrar album
```bash
curl --location --request POST 'http://localhost:4000/privatelibrary/UploadAlbum' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Id": "",
                "Name": "Persona 3 Original Soundtrack",
                "ImageAddress": "D:/Music/Persona 3 and 4 OST/Persona 3",
                "ImageName": "cover",
                "ImageType": ".jpg"
            }'
```

### UploadMusic
#### Registrar metadato de archivo mp3
```bash
curl --location --request POST 'http://localhost:4000/privatelibrary/UploadMusic' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Id": "",
                "Name": "Archivo Prueba",
                "ImageAddress": "pruebaAlbum/imagenPrueba",
                "ImageName": "imagenPrueba",
                "ImageType": ".jpg"
            }
'
```
  ### UploadSong
#### Registrar cancion
```bash
curl --location --request POST 'http://localhost:4000/privatelibrary/UploadSong' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Id": "",
                "Title": "The Poem For Everyone'\''s Souls",
                "UploaderId": "frews",
                "ArtistId": "Shoji Meguro",
                "MultimediaId": "b6f5d407-8fc2-4616-934c-ff2f92a11563",
                "Composer": "Not Shigeru Meguro",
                "Producer": "Not Atlus",
                "Duration": "420",
                "ReleaseYear": "2009",
                "AlbumId": "fccdffbd-cca1-4b9b-8882-5067d8da2060",
                "GenreId": "5",
                "StatusId": ""
            }
'
```

## Métodos PUT
### requestSong
#### Registrar solcitud en local
```bash
curl --location --request PUT 'http://localhost:4000/privatelibrary/requestSong?songId=f3deda75-b392-4143-a2ba-20c5e3fbd6be'
```

## Métodos GET
### ShowGenre
#### Mostrar generos
```bash
curl --location --request GET 'http://localhost:4000/privatelibrary/SearchGenre'
```

### ShowAlbum
#### Mostrar albumes
```bash
curl --location --request GET 'http://localhost:4000/privatelibrary/SearchAlbum'
```

#### Mostrar album especifico
```bash
curl --location --request GET 'http://localhost:4000/privatelibrary/SearchAlbum?albumId=afe514e5-0c9d-4fba-85d6-7c3a2d1d2642'
```

### ShowMusic
#### Mostrar metadatos de archivos mp3
```bash
curl --location --request POST 'http://localhost:4000/privatelibrary/searchMusic'
```

### ShowSong
#### Mostrar datos de canciones
```bash
curl --location --request GET 'http://localhost:4000/privatelibrary/searchSong'
```
#### Mostrar datos de canción especifica
```bash
curl --location --request GET 'http://localhost:4000/privatelibrary/searchSong?name=poem'
```

### queryGenreSongs
#### Mostrar canciones de un genero
```bash
curl --location --request GET 'http://localhost:4000/privatelibrary/queryGenreSongs?genreId=5'
```

### queryAlbumSongs
#### Mostrar datos de canciones de un album
```bash
curl --location --request GET 'http://localhost:4000/privatelibrary/queryAlbumSongs?albumId=f0a8f3a8-8952-46c4-911f-6a7ddb3dccc6'
```

### queryArtistSongs
#### Mostrar datos de canciones de un artista
```bash
curl --location --request GET 'http://localhost:4000/privatelibrary/queryArtistSongs?artistId=88f96978-6f13-483c-8a46-10b3e4d52962'
```