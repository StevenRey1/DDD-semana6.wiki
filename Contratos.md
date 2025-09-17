***

***

# Microservicio 1: Registro de Eventos

### Responsabilidades
- Escuchar comando-tracking
- Registrar eventos clave del negocio (registro de usuario, compra, u otros eventos relevantes).
- Publicar el evento con toda la información (evento gordo) para que otros microservicios reaccionen.
- Consultar los eventos registrados por usuario.

### Comando

- **Nombre:** EventoCommand
- **Endpoint:** POST `/eventos`  
- **Request:**
```json
{
 "comando":"Iniciar | Cancelar",
 "idTransaction": "222e4567-e89b-12d3-a456-98546546544", // Opcional
 "data":
 {
    "tipoEvento": "venta_creada",
    "id_evento":"222e4567-e89b-12d3-a456-98546546544", // Opcional
    "idReferido": "123e4567-e89b-12d3-a456-426614174004",
    "idSocio": "123e4567-e89b-12d3-a456-426614174004",
    "monto": 150.50,
    "fechaEvento": "2025-09-09T20:00:00Z"
 }
}

```
- **Response:** HTTP 202 Accepted

### Consulta

- **Nombre:** ObtenerEventosSocioQuery  
- **Endpoint:** GET `/eventos/{idSocio}`  
- **Response (200):**
```json
{
  "idSocio": "uuid",
  "eventos": [
    {
      "idEvento": "uuid",
      "idReferido": "123e4567-e89b-12d3-a456-426614174004",
      "monto": 150.50,
      "fechaEvento": "2025-09-09T20:00:00Z",
      "estado_evento": "pagado"
      "ganancia": 10.0
    },
    ...
  ]
}
```

### Evento publicado

- **Nombre:** EventoProcesado  
- **Estructura:**
```json
{   
    "idTransaction": "222e4567-e89b-12d3-a456-98546546544",
    "idEvento": "uuid",
    "tipoEvento": "venta_creada",
    "idReferido": "123e4567-e89b-12d3-a456-426614174004",
    "idSocio": "123e4567-e89b-12d3-a456-426614174004",
    "monto": 150.50,
    "estado_evento": "pendiente | rechazado | pago_completado",
    "fechaEvento": "2025-09-09T20:00:00Z"
}
```
- **Tópico Pulsar:** `eventos-tracking` 

***

# Microservicio 2: Seguimiento de Referidos

### Responsabilidades

- Escucha comando-referido.
- Crear enlaces únicos para referidos.
- Rastrear acciones y confirmar ventas referidas.
- Publicar eventos de referido generado, referido confirmada o referido rechazada.
- Consultar referidos de un embajador.

### Comando

- **Nombre:** ReferidoCommand  
- **Endpoint:** POST `{idSocio}/referidos`  
- **Request:**
```json
{
 "comando":"Iniciar | Cancelar",
 "idTransaction": "222e4567-e89b-12d3-a456-98546546544", // Opcional
 "data":
 {   
    "idEvento": "uuid",
    "tipoEvento": "venta_creada",
    "idReferido": "123e4567-e89b-12d3-a456-426614174004",
    "monto": 150.50,
    "estado_evento": "pendiente",
    "fechaEvento": "2025-09-09T20:00:00Z"
 }
}

```
- **Response:** HTTP 202 Accepted

### Consulta

- **Nombre:** ObtenerReferidosPorUsuarioQuery  
- **Endpoint:** GET `/referidos/{idSocio}`  
- **Response (200):**
```json
{
  "idSocio": "uuid",
  "referidos": [
    {  
      "idEvento": "uuid",
      "idReferido": "uuid",
      "tipoEvento": "venta_creada",
      "monto": 150.50,
      "estado_evento": "pendiente",
      "fechaEvento": "2025-09-09T20:00:00Z",
    },
    ...
  ]
}
```

### Eventos publicados


- **ReferidoProcesado**
```json
{
  "idTransaction": "222e4567-e89b-12d3-a456-98546546544",
  "idEvento": "uuid",
  "idSocio": "uuid",
  "monto": 123.45,
  "estado_referido": "confirmado | rechazado",
  "fechaEvento": "2025-09-09T20:00:00Z"
}
```


- **Tópico Pulsar Confirmación:** `eventos-referido`

### Suscripciones

- Escucha `ReferidoCommand` (tópico `comando-referido`).

***

# Microservicio 3: Procesamiento de Pagos

### Responsabilidades

- Procesar pagos solicitados basados en ventas referidas.
- Consultar estados de pago.
- Publicar eventos de pago solicitado, completado o rechazado.

### Comando

- **Nombre:** PagoCommand  
- **Endpoint:** POST `/pagos`  
- **Request:**
```json
{
 "comando":"Iniciar | Cancelar",  
 "idTransaction": "222e4567-e89b-12d3-a456-98546546544", // Opcional
 "data":
 {
  "idEvento": "uuid",
  "idSocio": "uuid",
  "monto": 123.45,
  "fechaEvento": "2025-09-09T20:00:00Z"
 }
}
```
- **Response:** HTTP 202 Accepted

### Consulta

- **Nombre:** ObtenerEstadoPagoQuery  
- **Endpoint:** GET `/pagos/{idPago}`  
- **Response (200):**
```json
{
  "idTransaction": "222e4567-e89b-12d3-a456-98546546544",
  "idPago": "uuid",
  "idSocio": "uuid",
  "pago": 123.45,
  "estado_pago": "solicitado | completado | rechazado",
  "fechaPago": "2025-09-09T20:00:00Z",
}
```

### Eventos publicados

- **PagoProcesado**
```json
{
  "idTransaction": "222e4567-e89b-12d3-a456-98546546544",
  "idPago": "uuid",
  "idEvento": "uuid",
  "idSocio": "uuid",
  "monto": 123.45,
  "estado_pago": "solicitado | completado | rechazado",
  "fechaPago": "2025-09-09T20:00:00Z"
}
```

- **Tópico Pulsar:** `eventos-pago`

### Suscripciones

- Escucha `PagoCommand` (tópico `comando-pago`).

***

# Microservicio 4: Notificaciones (actualizado)

### Responsabilidades

- Escuchar eventos clave para enviar comunicaciones (correo, SMS, push).
- Registrar y consultar el historial y estado de las notificaciones enviadas.
- Publicar evento de seguimiento cuando una notificación es enviada correctamente.

***

### Comando

- **Nombre:** NotificacionCommand  
- **Endpoint:** POST `/notificaciones`  
- **Request:**
```json
{
  "idSocio": "uuid",
  "notificaciones":[
{},{}]

}
```
- **Response:** HTTP 202 Accepted

***

### Consulta

- **Nombre:** ObtenerNotificacionesUsuarioQuery  
- **Endpoint:** GET `/notificaciones/{idUsuario}`  
- **Response (200):**
```json
{
  "idUsuario": "uuid",
  "notificaciones": [
    {
      "idNotificacion": "uuid",
      "tipo": "string",
      "mensaje": "string",
      "fechaEnvio": "2025-09-09T20:00:00Z",
      "estado": "enviado | error"
    }
  ]
}
```

***

### Evento publicado

- **Nombre:** `NotificacionEnviada`  
- **Estructura del Evento:**
```json
{
  "idNotificacion": "uuid",
  "mensaje": "str",
  "canal":"str"
}
```
- **Tópico Pulsar:** `eventos-notificaciones`

***

### Suscripciones

- Escucha los siguientes eventos:
  - `comando-notificaciones`
