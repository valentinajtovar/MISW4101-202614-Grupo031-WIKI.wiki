| Identificador | HU002 |
|---|---|
| Nombre | Crear receta |
| Descripción | Como chef ejecutivo, quiero registrar una nueva receta con nombre, descripción, tiempo de preparación, dificultad, porciones e ingrediente principal, para mantener actualizado el recetario. |
| Criterios de aceptación | * El campo **Nombre** debe ser obligatorio y no puede estar vacío.<br><br>* El campo **Descripción** debe ser obligatorio y no puede estar vacío.<br><br>* El campo **Tiempo (minutos)** debe ser obligatorio y debe contener un valor numérico mayor que cero.<br><br>* El campo **Dificultad** debe ser obligatorio y debe permitir seleccionar entre las opciones **Fácil, Media o Difícil**.<br><br>* El campo **Porciones** debe ser obligatorio y debe contener un valor numérico mayor que cero.<br><br>* El campo **Ingrediente Principal** debe ser obligatorio y debe permitir seleccionar un ingrediente registrado.<br><br>* Al seleccionar **Crear Receta**, la información ingresada debe validarse antes de registrar la receta.<br><br>* Si la receta se crea correctamente, debe agregarse al recetario y aparecer en el listado de recetas.<br><br>* El botón **Cancelar** debe permitir abandonar el formulario sin crear la receta.<br><br>* El botón **Gestionar Ingredientes** debe permitir acceder a la gestión de ingredientes para registrar un ingrediente que aún no se encuentre disponible. |
| Mockups | <img alt="imagen" src="https://github.com/user-attachments/assets/f88770ab-0073-4068-a51f-6ad7a2497612" />  |


## Revisión

| Criterio | Comentario | Realizado por | Solucionado |
|---|---|---|---|
| Completo | Cumple. La historia detallada especifica los campos necesarios para crear una receta, sus validaciones, las acciones de crear y cancelar, la posibilidad de gestionar ingredientes y el resultado esperado después de crearla. | Valentina Jiménez | Sí |
| Consistente | Cumple. La descripción, los criterios de aceptación y el mockup son coherentes entre sí. Los campos Nombre, Descripción, Tiempo, Dificultad, Porciones e Ingrediente Principal aparecen en el formulario y corresponden con la funcionalidad descrita. | Valentina Jiménez | Sí |
| Negociable | Cumple. La historia establece qué debe permitir la creación de una receta, pero los detalles de implementación y presentación pueden ajustarse durante el desarrollo sin modificar el objetivo de la historia. | Valentina Jiménez | Sí |
| Valiosa | Cumple. La historia aporta valor al chef ejecutivo porque permite registrar nuevas recetas y mantener actualizado el recetario de CookHub. | Valentina Jiménez | Sí |
| Estimable | Cumple. El alcance está claramente definido mediante los campos, validaciones y acciones requeridas, por lo que es posible estimar el esfuerzo necesario para desarrollarla. | Valentina Jiménez | Sí |
| Pequeña | Cumple. La historia se concentra en una funcionalidad específica: registrar una nueva receta. Aunque incluye validaciones y acceso a la gestión de ingredientes, su alcance sigue siendo acotado y puede desarrollarse dentro de un tiempo razonable. | Valentina Jiménez | Sí |
| Comprobable | Cumple. Los criterios de aceptación permiten verificar mediante pruebas que los campos sean obligatorios, que los valores sean válidos, que la receta se registre correctamente, que pueda cancelarse la operación y que se pueda acceder a la gestión de ingredientes. El mockup también permite comprobar la interfaz esperada. | Valentina Jiménez | Sí |
