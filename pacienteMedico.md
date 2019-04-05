#### GET PACIENTESMEDICO

Devuelve todas las relación de los pacientes con los médicos

```
GET: localhost:3000/pacienteMedico
```

***

#### GET PACIENTEMEDICO CON IDPACIENTE

Devuelve las relaciones de un paciente con los médicos de todas las especialidades

```
GET: localhost:3000/pacienteMedico/:id
```

***

#### POST PACIENTEMEDICO

Crea la relación entre paciente y médico

```
POST: localhost:3000/pacienteMedico/:id
```

Datos necesarios:

* id_medico: { type:String, ref: 'medico', required },
* id_paciente:{ type:SString, ref: 'paciente', required },
* descripionActual: { type: String },

***

#### PUT PACIENTEMEDICO

Modifica la relación entre paciente y médicos
Actualiza la cantidad de usuarios que contiene un médico +1 o -1

```
PUT: localhost:3000/pacienteMedico/:id
```


