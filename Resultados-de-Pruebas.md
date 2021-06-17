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

#### Registro con éxito
```bash

```

#### Registro con éxito
```bash

```

#### Registro con éxito
```bash

```

#### Registro con éxito
```bash

```

#### Registro con éxito
```bash

```