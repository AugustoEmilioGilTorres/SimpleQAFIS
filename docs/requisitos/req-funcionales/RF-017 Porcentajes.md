# RF-017 Porcentajes
## Objetivo
Mostar en el dashboard principal porcentajes de las pruebas ya realizadas al lado de cada sector y las que faltan por realizar, se muestra en la parte superior un porcentaje de todas las pruebas realizadas por el usuario en base al total de pruebas asignadas<br>
## Alcance
Apartado principal para las cuentas TESTER. <br>
## Actores
## Actor principal
•	Usuario TESTER
## Disparador
El usuario TESTER entra a la pantalla principal <br>
## Precondiciones
•	RF-012: el usuario TESTER cuenta con tags asignadas. <br>
## Postcondiciones
## En éxito
El usuario TESTER puede ver las pruebas realizadas y las que le falten por realizar.<br>
## En fallo
No se muestran los porcentajes ni de los sectores ni del total de pruebas realizadas.<br>
## Flujo principal
1.	El tester entra al apartado principal
2.	El sistema muestra el total de pruebas realizadas en cada sector.
3.	El sistema muestra el total de pruebas realizadas entre todos los sectores.
4.	El sistema muestra el total de pruebas que faltan por realizar en cada sector.
5.	El sistema muestra el total de pruebas que faltan por realizar en total.
## Flujos alternos
Ninguno. <br>
## Flujos de excepción
•	El usuario TESTER no tiene asignado niguna tag: el sistema muestra no muestra ningun porcentaje.<br>
## Datos relevantes
## Entradas
•	Ninguna (se usa la sesión del usuario)
## Salidas
•	Porcentaje de pruebas realizadas en cada sector<br>
•	Porcentaje de pruebas realizadas en total<br>
• Porcentaje de pruebas que faltan por realizar en cada sector<br>
• Porcentaje de pruebas que faltan por realizar en total
