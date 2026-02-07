# Informe – Modelado BPMN del Proceso de Agendamiento de Citas

## 1. Descripción general del proceso
El proceso de agendamiento de citas médicas permite a los pacientes de la Clínica Salud Viva programar una atención médica de forma digital, garantizando eficiencia operativa y una mejor experiencia de usuario.

El flujo inicia cuando el paciente solicita una cita y finaliza con la confirmación enviada por el sistema.

## 2. Actores involucrados
- Paciente: inicia el proceso y selecciona las opciones de atención.
- Sistema de Citas: valida la información, registra la cita y gestiona las notificaciones.
- Clínica: mantiene actualizada la agenda médica.

## 3. Flujo del proceso
El paciente selecciona la especialidad y el tipo de atención. El sistema valida la disponibilidad de médicos y fechas. Si no existe disponibilidad, el paciente debe realizar una nueva selección. Si existe disponibilidad, la cita se registra y se envía una confirmación automática.

## 4. Decisiones clave
El punto crítico del proceso es la validación de disponibilidad, ya que determina si el flujo puede continuar o si el paciente debe reiniciar parte del proceso.

## 5. Aplicación al cliente real
El modelo BPMN puede adaptarse fácilmente a otros centros médicos o empresas de servicios que requieran agendamiento de recursos, ajustando roles, reglas de disponibilidad o canales de notificación.

## 6. Buenas prácticas BPMN aplicadas
- Uso claro de eventos de inicio y fin
- Separación de responsabilidades mediante lanes
- Gateways correctamente definidos
- Flujo lógico y legible sin cruces innecesarios
