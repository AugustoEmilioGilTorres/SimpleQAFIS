#  HU-009: Levantar la issue
Como usuario reportando un problema (DEV o TESTER), quiero que al llenar todos los campos obligatorios del formulario se habilite el botón para levantar la issue y, al presionarlo, se cree la issue mediante la API de GitHub recibiendo confirmación para continuar con la prueba.


Mientras los campos obligatorios estén incompletos, el botón no permitirá interacción. Si decido cerrar la pestaña del formulario, no se activará la opción de terminar prematuramente y podré seguir con los pasos de manera normal; y si falla la API de GitHub, el sistema me mostrará un mensaje de error conservando los datos capturados para reintentar.
