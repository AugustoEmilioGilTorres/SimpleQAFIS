#  HU-007: Sector de pruebas realizadas
Como usuario autenticado (DEV o TESTER), quiero que al terminar al menos una prueba el sistema cree un nuevo sector de pruebas realizadas donde se muestre mi ejecución con un color que indique si fue completada exitosamente, completada con issue o no se pudo completar.


Si el sector de pruebas realizadas ya existe, el sistema simplemente añadirá la nueva prueba terminada a dicho sector; mientras que si falla el registro en el historial, me mostrará un mensaje de error conservando el resultado para reintentar.
