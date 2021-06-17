# Pruebas de servicio de cuentas
## Métodos GET
### Método GetAccount
#### Consultar cuentas sin params
```bash
curl --location --request GET 'http://localhost:4000/account/getAccount'

```
#### Consultar cuenta con username
```bash
curl --location --request GET 'http://localhost:4000/account/getAccount?username=frews'
```

## Método POST
### Login 
#### Login con administrador
```bash
curl --location --request POST 'http://localhost:4000/account/login' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Username": "correoAdmin@hotmail.com",
                "PasswordString": "4105751805"
}'
```

#### Login con Usuario
```bash
curl --location --request POST 'http://localhost:4000/account/login' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Username": "delmanclen@hotmail.com",
                "PasswordString": "-5118730917"
}'
```
#### Passowrd incorrecto
```bash
curl --location --request POST 'http://localhost:4000/account/login' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Username": "delmanclen@hotmail.com",
                "PasswordString": "4105751805"
}'
```

#### Login con usuario no existente
```bash
curl --location --request POST 'http://localhost:4000/account/login' \
--header 'Content-Type: application/json' \
--data-raw '{
                "Username": "ddd",
                "PasswordString": "dd"
}'
```

### Método RegisterNewAccount
#### Registro con éxito
```bash
curl --location --request POST 'http://localhost:4000/account/registerNewAccount' \
--header 'Content-Type: application/json' \
--data-raw '{
                "AccountId": "0b0fd9fd-7512-4049-a677-ab26be0ad4a2",
                "Username": "faraon",
                "Email": "ds@gmail.com",
                "IsUser": 1,
                "StatusId": 1,
                "Status": {
                    "StatusId": 1,
                    "Name": "Activo"
                },
                "Passwords": [
                    {
                        "PasswordId": "82f92dfb-dba9-4985-b295-301f2741ddf6",
                        "PasswordString": "Activo",
                        "OwnerId": "0b0fd9fd-7512-4049-a677-ab26be0ad4a2"
                    }
                ]
            }'
```

#### Registrar cuenta con mismo email
```bash
curl --location --request POST 'http://localhost:4000/account/registerNewAccount' \
--header 'Content-Type: application/json' \
--data-raw '{
                "AccountId": "0b0fd9fd-7512-4049-a677-ab26be0ad4a2",
                "Username": "faraon",
                "Email": "ds@gmail.com",
                "IsUser": 1,
                "StatusId": 1,
                "Status": {
                    "StatusId": 1,
                    "Name": "Activo"
                },
                "Passwords": [
                    {
                        "PasswordId": "82f92dfb-dba9-4985-b295-301f2741ddf6",
                        "PasswordString": "Activo",
                        "OwnerId": "0b0fd9fd-7512-4049-a677-ab26be0ad4a2"
                    }
                ]
            }'
```

#### Registro con cuerpo vacío
```bash
curl --location --request POST 'http://localhost:4000/account/registerNewAccount' \
--data-raw ''
```
## Métodos PUT
### Método UpdateAccount
#### Actualización de datos con éxito
```bash
curl --location --request PUT 'http://localhost:4000/account/updateAccount' \
--header 'Content-Type: application/json' \
--data-raw '{
                "AccountId": "86c8fbf6-678a-4f3c-a103-4e7b02e411e6",
                "Username": "faraonNUEVO",
                "Email": "nuevocambiado@gmail.com"
            }'
```
#### Actualizar con email duplicado
```bash
curl --location --request PUT 'http://localhost:4000/account/updateAccount' \
--header 'Content-Type: application/json' \
--data-raw '{
                "AccountId": "86c8fbf6-678a-4f3c-a103-4e7b02e411e6",
                "Username": "faraon",
                "Email": "zS18012143@estudiantes.uv.mx"
            }'
```

### Método BanAccount
#### Banear con exito
```bash
curl --location --request PUT 'http://localhost:4000/account/BanAccount?accountId=da43f900-890f-469e-90b3-18cdfacce74b'
```

#### Cuenta no encontrada
```bash
curl --location --request PUT 'http://localhost:4000/account/BanAccount?accountId=444'
```

#### Banear cuenta baneada
```bash
curl --location --request PUT 'http://localhost:4000/account/BanAccount?accountId=da43f900-890f-469e-90b3-18cdfacce74b'
```
#### Banear cuenta administrador
```bash
curl --location --request PUT 'http://localhost:4000/account/BanAccount?accountId=537a412b-e084-474a-a68d-705982b61802'
```

### UpdatePassword
#### Passowrd actualizada
```bash
curl --location --request PUT 'http://localhost:4000/account/UpdatePassword' \
--header 'Content-Type: application/json' \
--data-raw '{
                        "PasswordId": "d034ddb8-97c5-45e0-9bab-bd46f040f092",
                        "PasswordString": "RA4",
                        "OwnerId": "8fa5e2b8-9d8a-444d-9901-81f0b8ad3dbd"
                    }'
```

#### No se encuentra el password
```bash
curl --location --request PUT 'http://localhost:4000/account/UpdatePassword' \
--header 'Content-Type: application/json' \
--data-raw '{
                        "PasswordId": "52374be9-a9a6-4dda-b3d6-4b736b7a9006",
                        "PasswordString": "RA4",
                        "OwnerId": "6e879fb7-c573-4d47-928a-ec6d24d6df04"
                    }'
```

