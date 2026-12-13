{
"periodo_lectivo": 2025,
"grado_a_matricularse": 1,
"cod_estado_ficha_matricula": 1,
"estudiante": {...},
"formacion_general_opciones": [1, 3],
"autorizacion_uso_fotos": true,
"confirmacion_datos_entregados": true,
"enterado_envio_reglamento": true
}

como enviar al back
{
"periodo_lectivo": 2025,
"grado_a_matricularse": 8,
"matricula_nueva": false,
"cod_estado_ficha_matricula": 1,
"autorizacion_uso_fotos": true,
"confirmacion_datos_entregados": true,
"enterado_envio_reglamento": true,
"estudiante": {
"run_estudiante": 12345678,
"dv_rut_estudiante": "9",
"nombres": "Juan",
"apellido_paterno": "Pérez",
"fecha_nacimiento": "2010-05-15",
"cod_genero": 1
},
"antecedentes_personales": {
...
},
...
}

// información para optimización de endpoint

Sí, pásale el error completo al backend, pero también
explícale el contexto:

❌ Error en el frontend: timeout de 20 segundos excedido al
crear ficha de matrícula

Error completo:
AxiosError: timeout of 20000ms exceeded

Contexto:

- El endpoint POST /ficha-matricula está tardando más de 20
  segundos en responder
- El proceso incluye múltiples inserts y envío de correo con
  adjunto
- Temporalmente aumenté el timeout a 60 segundos en el front,
  pero no es la solución ideal

Solicitud:
¿Puedes optimizar el endpoint? Algunas sugerencias:

1. Mover el envío de correo a una cola asíncrona
   (jobs/workers)
2. Revisar si los inserts se pueden optimizar (transacciones,
   bulk inserts)
3. Considerar responder al cliente primero y procesar el
   correo en background

Lo ideal es que el backend responda inmediatamente después
de guardar los datos y envíe el correo de forma asíncrona
(usando colas como Bull, BullMQ, RabbitMQ, etc.). Así la
respuesta sería instantánea y el correo se enviaría en
segundo plano.
