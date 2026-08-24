| Identificador | HU009 |
|---|---|
| Nombre | Eliminar recetas |
| Descripción | Como chef ejecutivo, quiero eliminar una receta existente, para mantener actualizado el recetario y retirar preparaciones que ya no estén disponibles. |
| Criterios de aceptación | * Cada receta debe tener disponible la opción **Eliminar** en el listado del recetario.<br><br>* Al seleccionar **Eliminar**, el sistema debe mostrar una ventana de confirmación indicando la receta que se desea eliminar.<br><br>* El usuario debe poder confirmar o cancelar la eliminación de la receta.<br><br>* Si el usuario selecciona **Cancelar**, la receta debe permanecer registrada y no se deben realizar cambios.<br><br>* Si el usuario selecciona **Aceptar**, la receta debe eliminarse del recetario.<br><br>* Después de confirmar la eliminación, la receta debe desaparecer del listado de recetas.<br><br>* En caso de que ocurra un error durante la eliminación, se debe informar al usuario y mantener la receta registrada. |
| Mockups |<img alt="imagen" src="https://github.com/user-attachments/assets/27b26174-674c-49fd-83e1-e020d70ff5a2" />|



### Revisión V1 — HU009 Eliminar recetas

| Criterio | Comentario | Realizado por | Solucionado |
|---|---|---|---|
| **Completo** | La historia contempla la opción de eliminar una receta, la confirmación de la operación, la posibilidad de cancelar, la actualización del listado y el manejo de errores durante la eliminación. | Valentina Jiménez | Sí |
| **Consistente** | La descripción, los criterios de aceptación y el mockup son consistentes. La opción **Eliminar** está contemplada en el listado y la ventana de confirmación corresponde con el flujo descrito en los criterios de aceptación. | Valentina Jiménez | Sí |
| **Negociable** | La historia define el comportamiento necesario para eliminar una receta, pero permite flexibilidad en aspectos como el diseño de la ventana de confirmación, la distribución visual y la forma de mostrar los mensajes de error. | Valentina Jiménez | Sí |
| **Valiosa** | La historia genera valor para el chef ejecutivo porque permite retirar del recetario preparaciones que ya no estén disponibles y mantener actualizada la información del sistema. | Valentina Jiménez | Sí |
| **Estimable** | La funcionalidad está claramente delimitada al proceso de eliminación de una receta y sus escenarios principales, por lo que las tareas necesarias pueden identificarse y estimarse. | Valentina Jiménez | Sí |
| **Pequeña** | La historia se concentra únicamente en la eliminación de una receta existente. La consulta, creación, edición y consulta del detalle corresponden a historias independientes. | Valentina Jiménez | Sí |
| **Comprobable** | Los criterios de aceptación permiten comprobar la disponibilidad de la opción **Eliminar**, la ventana de confirmación, los comportamientos de **Aceptar** y **Cancelar**, la desaparición de la receta del listado y el manejo de errores. | Valentina Jiménez | Sí |