## CONSUMO DE LOS EDPOINTS

Para poder realizar el consumo de los endpoint, en init necesitara un token el cuál tendrá que generarlo con el siguiente proceso.

Primero tendrá que registrarse con el siguiente comando, el cuál se lo muestra a continuación:

# POST

# 1. REGISTER 

El siguiente url será el que deberá utilizar para poder realizar el registro:

```jsx title= Curl location
https://770f9b7c-4111-4a6b-9ace-447c99efdd8f.mock.pstmn.io/register
```
Para poder registrarse , tendrá que enviar un json con los siguientes datos:

```jsx title= Body
{
    "username": "Daniel Llerena",
    "email": "daniel.llerena@kfc.com.ec",
    "password": "Maker*4033",
    "confirm_password": "Maker*4033"
}
```
Como respuesta obtendrá el siguiente json:

```jsx title= Example request
curl --location 'https://770f9b7c-4111-4a6b-9ace-447c99efdd8f.mock.pstmn.io/register' \
--data-raw '{
    "username": "Daniel Llerena",
    "email": "daniel.llerena@kfc.com.ec",
    "password": "Maker*4033",
    "confirm_password": "Maker*4033"
}'
```
Al finalizar el registro observará su username y email.

```jsx title= Example response 
{
  "data": {
    "username": "Dylan",
    "email": "dylan@gmail.com"
  },
  "msg": "Ok"
}
```
Las credenciales para loguearse serán el email y el password.

# Login 

El siguiente url será el que deberá utilizar para poder realizar el login:

```jsx title= Body raw json
https://770f9b7c-4111-4a6b-9ace-447c99efdd8f.mock.pstmn.io/login
```

Para loguearse , tendrá que enviar un json con los siguientes datos:

```jsx title= Body raw json

{
    "email": "daniel.llerena@kfc.com.ec",
    "password": "Maker*4033"
}
```

```jsx title= Example request

curl --location 'https://770f9b7c-4111-4a6b-9ace-447c99efdd8f.mock.pstmn.io/login' \

--data-raw '{
    "email": "dylan@gmail.com",
    "password": "SecurePass123!"
}'
```
Una vez que se haya registrado, deberá obtener un token el cuál tendrá que utilizar para consumir los endpoints.

```jsx title= Example response 

{
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2Nzg2OWRiOWI4YTIxMjQ1ODNhZGYzYjAiLCJ1c2VyX2lkIjoiNjc4NjlkYjliOGEyMTI0NTgzYWRmM2IwIiwiZW1haWwiOiJkeWxhbkBnbWFpbC5jb20iLCJleHAiOjE3MzY5NjE4NjV9.bkweXdeQ4JRoBAamkbDEBgrdEadvvJIupXI_cO8ktKo"
  },
  "msg": "Ok"
}
```

El token que se genere solo funcionará por un lapso de 24 horas, y tendrá que volver a seguir el proceso de login para obtener un nuevo token.