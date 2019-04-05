
## CONSULTA

#### GET CONSULTAS

Devuelve todas las consultas

```
GET: localhost:3000/consulta
```

#### GET CONSULTAS PACIENTE

Consulta por el id del paciente y el estado de la consulta, puede ver consultas pendientes, canceladas, terminadas...

```
GET: localhost:3000/consulta/paciente/:id/:estado
```

#### GET CONSULTAS MEDICO

Consulta por el id del médico, el estado de la consulta, y la especialidad. Puede ver consultas pendientes, canceladas, terminadas...

```
GET: localhost:3000/consulta/medico/:id/:especialidad/:estado
```

#### GET CONSULTAS ADMINISTRADOR

Devuelve las consultas de todos los médicos y filtrado por estado

```
GET: localhost:3000/consulta/administrador/:estado
```

#### GET HORAS DISPONIBLES DE CONSULTA DEL MÉDICO

Devuelve lashoras de las consultas médicas ocupadas

```
GET: localhost:3000/consulta/horasdisponibles/:id/:especialidad/:fecha
```

#### POST CONSULTAS

Crea una consulta

```
POST: localhost:3000/consulta
```

#### PUT CONSULTAS

Acualiza una consulta

```
POST: localhost:3000/consulta/:id
```
