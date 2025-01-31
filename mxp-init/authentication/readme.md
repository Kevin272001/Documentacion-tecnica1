## CONSUMO DE LOS EDPOINTS

Para poder realizar el cosumo de los endpoint, en init necesitara un token el cuál tendrá que generarlo con el siguiente proceso.

Primero tendrá que registrarse con el siguiente comando, el cuál se lo muestra a continuación:

# POST

# 1. REGISTER 

https://770f9b7c-4111-4a6b-9ace-447c99efdd8f.mock.pstmn.io/register



```jsx title= Body
{
    "username": "Daniel Llerena",
    "email": "daniel.llerena@kfc.com.ec",
    "password": "Maker*4033",
    "confirm_password": "Maker*4033"
}
```


```jsx title= Example request
curl --location 'https://770f9b7c-4111-4a6b-9ace-447c99efdd8f.mock.pstmn.io/register' \
--data-raw '{
    "username": "Daniel Llerena",
    "email": "daniel.llerena@kfc.com.ec",
    "password": "Maker*4033",
    "confirm_password": "Maker*4033"
}'
```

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

https://770f9b7c-4111-4a6b-9ace-447c99efdd8f.mock.pstmn.io/login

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

```jsx title= Example response 

{
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2Nzg2OWRiOWI4YTIxMjQ1ODNhZGYzYjAiLCJ1c2VyX2lkIjoiNjc4NjlkYjliOGEyMTI0NTgzYWRmM2IwIiwiZW1haWwiOiJkeWxhbkBnbWFpbC5jb20iLCJleHAiOjE3MzY5NjE4NjV9.bkweXdeQ4JRoBAamkbDEBgrdEadvvJIupXI_cO8ktKo"
  },
  "msg": "Ok"
}
```

El token que se genere solo funcionará por un lapso de 24 horas, y tendra que volver a seguir el proceso de login para obtener un nuevo token.