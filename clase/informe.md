# Taller 1 – Modelado BPMN
# Proceso de Agendamiento de Citas – Clínica Salud Viva
# Parte 1
## 1. Modelado del proceso

Durante la clase se modeló el proceso de agendamiento de citas médicas de la Clínica Salud Viva utilizando la notación BPMN 2.0.

El objetivo fue representar de manera clara el flujo del proceso, sus actores, decisiones y puntos críticos, separando responsabilidades mediante lanes.

## 2. Elementos identificados en el modelo
- Evento de inicio

Inicio de proceso de agendamiento (Solicitud de agendamiento de cita por parte del paciente)

- Evento de fin

Cita confirmada y notificación enviada o No disponibilidad de cita y notificación enviada

### Actividades principales:

- Seleccionar especialidad médica

- Seleccionar tipo de cita (presencial o virtual)

- Validar disponibilidad

- Seleccionar médico

- Seleccionar fecha disponible

- Registrar la cita en el sistema

- Enviar confirmación por correo o SMS

### Decisiones (Gateways)

¿Hay disponibilidad?

Sí → continuar con el registro de la cita

No → volver a seleccionar médico o fecha

### Roles del proceso

Paciente: inicia el proceso y define las opciones de atención.

Sistema de Citas: valida disponibilidad, registra la información y envía notificaciones.

Clínica (Operaciones / Agenda médica): administra disponibilidad y agenda médica.

## 3. Herramientas utilizadas

El modelo fue desarrollado utilizando:

draw.io

Notación BPMN 2.0

Trabajo colaborativo en clase (pizarra y revisión grupal)


## 4. Buenas prácticas aplicadas

Uso claro de evento de inicio y fin

Separación por lanes

Gateways correctamente definidos

Flujo lógico y legible

Responsabilidades bien delimitadas