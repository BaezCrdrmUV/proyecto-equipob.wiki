# Pruebas de servicio de cuentas
## Métodos GET
### Método GetAccount

```bash
curl --location --request GET 'http://localhost:4000/account/getAccount'
## CU-U-01: Registrar cuenta
Prueba de registrar cuenta 
```


```bash
curl --location --request POST 'http://localhost:4000/account/registerNewAccount' \
--header 'Content-Type: application/json' \
--data-raw '{
                "AccountId": "0b0fd9fd-7512-4049-a677-ab26be0ad4a2",
                "Username": "faraon",
                "Email": "superchidoRAA",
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