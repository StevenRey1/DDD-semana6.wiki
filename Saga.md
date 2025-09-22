# Definición de Eventos, Saga Log y Flujo de Trabajo de la Saga de Pagos

Este documento detalla los eventos clave, el funcionamiento del log de la saga, las acciones realizadas por la saga de pagos, los contratos de los eventos y el flujo de trabajo general del sistema.

## 1. Definición de Eventos

Los eventos son mensajes inmutables que notifican que algo significativo ha ocurrido en el sistema. Aquí se describen los eventos y comandos principales identificados:

### Eventos de Tracking y Comandos

*   **`ComandoTracking`**:
    *   **Propósito**: Representa un comando que se está rastreando en el sistema.
    *   **Campos**:
        *   `id`: Identificador único del comando.
        *   `tipo_comando`: Tipo de comando (e.g., "crear_evento", "procesar_pago").
        *   `id_socio`: Identificador del socio asociado.
        *   `monto`: Cantidad monetaria asociada.
        *   `fecha_creacion`: Marca de tiempo de creación del comando.

*   **`EventoCommand`**:
    *   **Propósito**: Un comando genérico para iniciar o cancelar una operación relacionada con un evento.
    *   **Campos**:
        *   `comando`: Enum (`Iniciar`, `Cancelar`).
        *   `data`: Objeto `EventoData` con los siguientes campos:
            *   `tipoEvento`: Tipo de evento (e.g., "reserva_creada").
            *   `id_evento`: Identificador del evento.
            *   `idReferido`: Identificador del referido.
            *   `idSocio`: Identificador del socio.
            *   `monto`: Monto asociado.
            *   `fechaEvento`: Fecha del evento.

### Eventos del Módulo de Pagos

*   **`ProcesarPago` (src/pagos/schema/eventos_pagos.py)**:
    *   **Propósito**: Comando para iniciar el procesamiento de un pago.
    *   **Campos**: `idTransaction`, `comando`, `idEvento`, `idSocio`, `monto`, `fechaEvento`.

*   **`PagoProcesado` (src/pagos/schema/eventos_pagos.py y src/eventosMS/modulos/sagas/infraestructura/schema/v1/eventos.py)**:
    *   **Propósito**: Notifica que un pago ha sido procesado.
    *   **Campos**: `idTransaction`, `idPago`, `idEvento`, `idSocio`, `monto`, `estado` (e.g., "APROBADO", "RECHAZADO"), `fechaEvento`.

### Eventos de la Saga (src/eventosMS/modulos/sagas/infraestructura/schema/v1/eventos.py)

*   **`IniciarSagaPago`**:
    *   **Propósito**: Evento de integración para iniciar la saga de pagos.
    *   **Campos (en `data`)**: `idTransaction`, `idEvento`, `tipoEvento`, `idReferido`, `idSocio`, `monto`, `estado`, `fechaEvento`.

*   **`EventoEventoRegistrado`**:
    *   **Propósito**: Indica que un evento ha sido registrado exitosamente.
    *   **Campos (en `data`)**: `idTransaction`, `idEvento`, `tipoEvento`, `idReferido`, `idSocio`, `monto`, `estado`, `fechaEvento`.

*   **`ReferidoProcesado`**:
    *   **Propósito**: Indica que un referido ha sido procesado.
    *   **Campos (en `data`)**: `tipoEvento`, `idEvento`, `idReferido`, `idSocio`, `monto`, `fechaEvento`, `estadoEvento`.

### Eventos de Dominio (Mencionados en `saga_reservas.py`)

*   **`CrearEvento`**: Evento de dominio que inicia el proceso de creación de un evento.
*   **`EventoError`**: Evento de dominio que indica un error en un paso de la saga.
*   **`EventoCompensacion`**: Evento de dominio que dispara una acción de compensación.
*   **`EventoRegistrado`**: Evento de dominio que indica que un evento ha sido registrado.

## 2. El Log de la Saga (`SagaLog`)

El log de la saga es un registro persistente del estado y progreso de cada instancia de la saga. Se implementa a través del modelo `SagaLog` y el `RepositorioSaga`.

*   **Modelo `SagaLog` (src/eventosMS/modulos/sagas/infraestructura/modelos.py)**:
    *   **Tabla**: `saga_log`
    *   **Campos**:
        *   `id`: UUID único para cada entrada del log.
        *   `id_transaction`: Identificador de la transacción (correlación) a la que pertenece la entrada.
        *   `tipo`: Tipo de entrada (`inicio`, `evento_ok`, `evento_error`, `comando`, `fin`).
        *   `nombre`: Nombre del evento o comando registrado (e.g., "CrearEvento", "ReferidoCommand").
        *   `paso`: Índice del paso de la saga al que corresponde la entrada.
        *   `estado`: Estado del paso (`RUNNING`, `OK`, `ERROR`, `COMPLETED`, `FAILED`, `PENDING`).
        *   `timestamp`: Marca de tiempo de la entrada.

*   **`RepositorioSaga` (src/eventosMS/modulos/sagas/infraestructura/repositorio_saga.py)**:
    *   **Funcionalidad**: Proporciona métodos para interactuar con el `SagaLog`, registrando el inicio, fin, comandos enviados, y eventos recibidos (tanto exitosos como con error) de una saga.
    *   **Métodos clave**: `registrar_inicio`, `registrar_fin`, `registrar_comando`, `registrar_evento_ok`, `registrar_evento_error`, `ultimo`.

## 3. Acciones de la Saga (`CoordinadorPagos`)

La saga `CoordinadorPagos` (definida en `src/eventosMS/modulos/sagas/aplicacion/coordinadores/saga_reservas.py`) orquesta una serie de transacciones distribuidas para gestionar el flujo de pagos y referidos.

*   **Nombre de la Saga**: "SagaPagos"
*   **Responsabilidades**:
    *   Escuchar eventos de dominio.
    *   Transformar eventos en comandos para otros microservicios.
    *   Publicar comandos.
    *   Registrar el estado de la saga en el `SagaLog`.
    *   Manejar errores y disparar compensaciones si es necesario.
    *   Coordinar el flujo de trabajo entre la creación de eventos, el procesamiento de referidos y la gestión de pagos.

## 4. Contratos de Eventos

Los contratos de eventos se definen principalmente a través de esquemas Avro en Python. Estos contratos aseguran que los eventos tengan una estructura consistente y predecible, facilitando la comunicación entre microservicios.

Estos contratos especifican los nombres de los campos, sus tipos de datos y si son obligatorios u opcionales, garantizando la interoperabilidad.

## 5. Flujo de Trabajo de la Saga de Pagos

La saga `CoordinadorPagos` sigue un patrón de orquestación para asegurar la consistencia eventual entre los diferentes microservicios (Eventos, Referidos, Pagos).

**Pasos de la Saga (`CoordinadorPagos.inicializar_pasos`):**

1.  **Inicio (Paso 0)**: La saga comienza. Se registra un `inicio` en el `SagaLog`.
2.  **Creación de Evento (Paso 1)**:
    *   **Comando**: `EventoCommand` (disparado por un evento `CrearEvento`).
    *   **Evento de Compensación**: `EventoCompensacion`.
    *   **Acción**: El `CoordinadorPagos` recibe un evento `CrearEvento`, lo transforma en un `EventoCommand` y lo publica. El `SagaLog` registra el comando como `PENDING`. Si el comando es exitoso, se registra `evento_ok` para `CrearEvento`.
3.  **Registro de Evento (Paso 2)**:
    *   **Comando**: `ReferidoCommand` (disparado por un evento `EventoRegistrado`).
    *   **Evento de Éxito**: `EventoRegistrado` (el evento de dominio que indica que el evento ha sido registrado).
    *   **Acción**: Tras el éxito del paso 1, la saga recibe un `EventoRegistrado`, lo transforma en un `ReferidoCommand` y lo publica para que el módulo de referidos lo procese. El `SagaLog` registra el comando como `PENDING`. Si el comando es exitoso, se registra `evento_ok` para `EventoRegistrado`.
4.  **Procesamiento de Pago (Paso 3)**:
    *   **Comando**: `PagoCommand` (disparado por un evento `ReferidoProcesado`).
    *   **Evento de Éxito**: `ReferidoProcesado` (el evento de dominio que indica que el referido ha sido procesado).
    *   **Acción**: Una vez que el referido es procesado (evento `ReferidoProcesado`), la saga genera un `PagoCommand` y lo envía al módulo de pagos para iniciar la transacción. El `SagaLog` registra el comando como `PENDING`. Si el comando es exitoso, se registra `evento_ok` para `ReferidoProcesado`.
5.  **Confirmación de Pago (Paso 4)**:
    *   **Acción**: La saga espera el evento `PagoProcesado` del módulo de pagos. Una vez recibido, se registra `evento_ok` para `PagoProcesado`.
6.  **Fin (Paso 5)**: La saga ha completado todos sus pasos exitosamente. Se registra un `fin` en el `SagaLog`.

**Manejo de Errores y Compensación**:
En cualquier paso de `Transaccion`, si se recibe un `EventoError`, la saga puede disparar un `EventoCompensacion` para revertir las acciones realizadas en pasos anteriores y mantener la consistencia del sistema. El `SagaLog` registra el `evento_error` correspondiente.

**Mecanismo de Escucha**:
La función `oir_mensaje` actúa como un listener global para `EventoDominio`. Cuando un evento de dominio llega, se crea una instancia de `CoordinadorPagos` (utilizando el `idTransaction` para correlacionar la saga) y se procesa el evento, avanzando la saga al siguiente paso o manejando errores.

---