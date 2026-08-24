| Identificador | HU006 |
|---|---|
| Nombre | Eliminar ingredientes |
| Descripción | Como chef ejecutivo, quiero eliminar ingredientes que no estén asociados a ninguna receta, para mantener actualizado el inventario sin afectar las recetas existentes. |
| Criterios de aceptación | * Cada ingrediente debe tener disponible la opción **Eliminar** en la sección de gestión de ingredientes.<br><br>* Antes de eliminar un ingrediente, el sistema debe mostrar una ventana de confirmación indicando el ingrediente que se desea eliminar.<br><br>* Si el ingrediente está asociado a una o más recetas, el sistema no debe permitir su eliminación y debe informar al usuario sobre la restricción.<br><br>* Si el ingrediente no está asociado a ninguna receta, el usuario debe poder confirmar su eliminación.<br><br>* Al confirmar la eliminación de un ingrediente no asociado a recetas, este debe desaparecer del listado de ingredientes.<br><br>* Si el usuario selecciona **Cancelar** en la ventana de confirmación, el ingrediente no debe ser eliminado.<br><br>* En caso de que ocurra un error durante la eliminación, se debe informar al usuario y mantener el ingrediente registrado. |
| Mockups | <img alt="imagen" src="https://github.com/user-attachments/assets/04f1c840-92ec-4db3-905b-be5afc6ca9e0" /> |


### Revisión V1

| Criterio | Comentario | Realizado por | Solucionado |
|---|---|---|---|
| Completo | La historia contempla el flujo completo de eliminación: selección de la opción Eliminar, confirmación de la operación, validación de si el ingrediente está asociado a recetas, eliminación cuando corresponde, cancelación de la operación y manejo de errores. | Valentina Jiménez | Sí |
| Consistente | Los criterios son consistentes con la descripción, ya que únicamente permiten eliminar ingredientes que no estén asociados a recetas. También son coherentes con HU004, donde la opción de eliminar se encuentra condicionada por el número de recetas asociadas. El mockup representa la ventana de confirmación de eliminación. | Valentina Jiménez | Sí |
| Negociable | La historia establece las reglas necesarias para proteger las recetas existentes, pero aspectos como el diseño del mensaje de confirmación y la forma de presentar los mensajes de error pueden ajustarse durante el desarrollo. | Valentina Jiménez | Sí |
| Valiosa | La historia genera valor para el chef ejecutivo porque permite mantener actualizado el inventario y retirar ingredientes que ya no se utilizan, evitando afectar recetas existentes. | Valentina Jiménez | Sí |
| Estimable | La historia tiene un alcance claro: seleccionar un ingrediente, validar sus asociaciones, solicitar confirmación y eliminarlo cuando sea posible. Además, contempla los escenarios de cancelación y error, por lo que el esfuerzo puede estimarse. | Valentina Jiménez | Sí |
| Pequeña | La historia se concentra exclusivamente en la eliminación de ingredientes. La consulta y creación de ingredientes están contempladas en HU004 y HU005, por lo que puede desarrollarse de manera independiente. | Valentina Jiménez | Sí |
| Comprobable | Los criterios de aceptación permiten comprobar los diferentes escenarios: ingrediente con recetas, ingrediente sin recetas, confirmación, cancelación y error durante la eliminación. Por lo tanto, pueden definirse casos de prueba para verificar cada comportamiento. | Valentina Jiménez | Sí |