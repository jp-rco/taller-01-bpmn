# Taller 1: Modelado de Proceso del Cliente con BPMN

## Andrés Ricaurte - Juan Ardila - Juan Restrepo

## Objetivo
Modelar un proceso de negocio real del cliente utilizando la notación BPMN, identificando eventos, actividades, decisiones (gateways), actores involucrados y puntos críticos del flujo.

## Caso base de referencia: Clínica Salud Viva
Durante este taller, todos los equipos trabajaron en clase con un caso base común antes de aplicarlo a un cliente real.

La Clínica Salud Viva es una institución médica de tamaño medio ubicada en una ciudad capital. Atiende pacientes tanto de manera presencial como virtual y cuenta con una plataforma digital que permite agendar citas médicas, recibir notificaciones y consultar el historial de atención.

El proceso de agendamiento es fundamental para garantizar una atención eficiente y organizada, especialmente en periodos de alta demanda.

## Proceso modelado en clase
**Agendamiento de Citas Médicas**

- Actor principal: Paciente
- Flujo: Solicitud de cita → Selección de especialidad → Tipo de atención → Médico → Fecha → Validación de disponibilidad → Confirmación
- Interacciones: Sistema de citas, base de datos, notificaciones por correo o SMS

## Proceso modelado - Cliente real 
**Proceso pedido de helado de yogurt**

- Actor principal: Cliente
- Flujo: Selección de tipo de helado → Tamaño → Toppings → Salsas → Validación de reglas → Verificación de disponibilidad → Cálculo de precio → Pago (aprobado/rechazado) → Preparación → Entrega
- Interacciones: Sistema/POS, validación de reglas, verificación de disponibilidad de insumos, generación de orden de preparación, procesamiento de pago y notificación de estado del pedido

## Herramientas utilizadas
- Lucidchart
- BPMN 2.0

## Contenido del repositorio
- `/clase`: modelo BPMN trabajado en clase e informe
- `/entrega`: modelo final aplicado al cliente real, informe y referencias
