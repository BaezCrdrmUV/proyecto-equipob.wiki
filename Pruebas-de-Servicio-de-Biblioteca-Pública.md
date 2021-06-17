## Métodos POST
### UploadGenre
#### Registrar genero
```bash
curl --location --request POST 'http://localhost:4000/publiclibrary/uploadGenre' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Id": "",
                "Name": "Genero Prueba"
            }'
```
### UploadAlbum
#### Registrar album
```bash
curl --location --request POST 'http://localhost:4000/publiclibrary/uploadAlbum' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Id": "",
                "Name": "Prueba Album",
                "ImageAddress": "pruebaAlbum/imagenPrueba",
                "ImageName": "imagenPrueba",
                "ImageType": ".jpg"
            }'
```

### UploadMusic
#### Registrar metadato de archivo mp3
```bash
curl --location --request POST 'http://localhost:4000/publiclibrary/uploadMusic' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Id": "",
                "Name": "Cancion Prueba",
                "FileType": ".mp3",
                "Address": "albumPrueba/cacnionPrueba.mp3",
                "Size": 8271089,
                "CreationDate": "2021-02-01T18:15:00Z"
            }'
```
      
### UploadMusic
#### Registrar solicitud de cancion
```bash
curl --location --request POST 'http://localhost:4000/publiclibrary/UploadSongRequest' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Id": "",
                "Title": "The Poem For Everyone'\''s Souls",
                "UploaderId": "3f835f14-8111-4a1d-8385-2871743290e6",
                "ArtistId": "88f96978-6f13-483c-8a46-10b3e4d52962",
                "MultimediaId": "437f223f-1f82-4a1c-b3b7-04bdc4188e0a",
                "Composer": "Shigeru Meguro",
                "Producer": "Atlus",
                "Duration": "420",
                "ReleaseYear": "2009",
                "AlbumId": "fccdffbd-cca1-4b9b-8882-5067d8da2060",
                "GenreId": "5",
                "StatusId": ""
            }'
```

## Métodos PUT
### ApproveSong
#### Aceptar solicitud
```bash
curl --location --request PUT 'http://localhost:4000/publiclibrary/ApproveSong?songId=f078f4ea-7663-4c78-9141-db5df4d8997a'
```
#### Negar aceptar solicitud rechazada
```bash
curl --location --request PUT 'http://localhost:4000/publiclibrary/ApproveSong?songId=cf8341f4-fe14-4761-be66-f24b517e68d3'
```
### RejectSong
#### Rechazar solicitud
```bash
curl --location --request PUT 'http://localhost:4000/publiclibrary/RejectSong?songId=cf8341f4-fe14-4761-be66-f24b517e68d3'
```

#### Negar rechazar solicitud aprobada
```bash
curl --location --request PUT 'http://localhost:4000/publiclibrary/RejectSong?songId=f078f4ea-7663-4c78-9141-db5df4d8997a'
```

## Métodos GET
### ShowGenre
#### Mostrar generos
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/SearchGenre'
```
### ShowGenre
#### Mostrar generos
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/SearchGenre'
```

### ShowAlbum
#### Mostrar albumes
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/SearchAlbum'
```

#### Mostrar album especifico
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/SearchAlbum?name=Album'
```

### ShowMusic
#### Mostrar metadatos de archivos mp3
```bash
curl --location --request POST 'http://localhost:4000/publiclibrary/searchMusic'
```
#### Mostrar metadatos de archivo mp3 especifico
```bash
curl --location --request POST 'http://localhost:4000/publiclibrary/searchMusic?name=Prueba'
```
### ShowSong
#### Mostrar datos de canciones
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/searchSong'
```
#### Mostrar datos de canción especifica
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/searchSong?name=poem'
```

### ShowPendingSongs
#### Mostrar solicitudes pendientes
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/showPendingSongs'
```

### ShowRejectedSongs
#### Mostrar solicitudes rechazadas
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/showRejectedSongs'
```

### queryGenreSongs
#### Mostrar canciones de un genero
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/queryGenreSongs?genreId=5'
```

### queryAlbumSongs
#### Mostrar datos de canciones de un album
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/queryAlbumSongs?albumId=f0a8f3a8-8952-46c4-911f-6a7ddb3dccc6'
```

### queryArtistSongs
#### Mostrar datos de canciones de un artista
```bash
curl --location --request GET 'http://localhost:4000/publiclibrary/queryArtistSongs?artistId=88f96978-6f13-483c-8a46-10b3e4d52962'
```