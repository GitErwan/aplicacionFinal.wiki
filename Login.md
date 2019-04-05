Hay dos logins diferentes, porque estos usuarios se guardan en tablas diferentes porque tienen atributos diferentes, y al hacer login necesitan credenciales diferentes

### LOGIN PARA EL PACIENTE  

```
POST: localhost:3000/login/paciente
```
**Datos necesarios:**

* tarjeta_sanitaria: { type: String, required },
* password: { type: String, required },

***

### LOGIN PARA EL MEDICO  

```
POST: localhost:3000/login/medico
```
**Datos necesarios:**

* usuario: { type: String, required },
* password: { type: String, required },
