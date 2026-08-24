| Identificador | HU005 |
|---|---|
| Nombre | Crear ingredientes |
| Descripción | Como chef ejecutivo, quiero crear ingredientes, para mantener actualizada la información del inventario. |
| Criterios de aceptación | * El campo **Nombre** debe ser obligatorio y no puede estar vacío.<br><br>* El campo **Tipo** debe ser obligatorio y debe permitir seleccionar una categoría de ingrediente.<br><br>* El campo **Unidad de Medida** debe ser obligatorio y debe permitir seleccionar una unidad de medida.<br><br>* El sistema debe permitir indicar si el ingrediente se encuentra **disponible** mediante la opción correspondiente.<br><br>* Al seleccionar **Crear Ingrediente**, la información ingresada debe validarse antes de registrar el ingrediente.<br><br>* No se debe permitir crear un ingrediente con información obligatoria incompleta.<br><br>* Si ya existe un ingrediente con el mismo nombre, se debe informar al usuario y no guardar el nuevo registro.<br><br>* Al crear correctamente el ingrediente, este debe aparecer en el listado de ingredientes.<br><br>* El botón **Cancelar** debe permitir abandonar el formulario sin guardar cambios. |
| Mockups | <img alt="imagen" src="https://github.com/user-attachments/assets/c4f22252-fedf-4425-b9c3-c2ea065d1953" /><br><br><img alt="imagen" src="https://github.com/user-attachments/assets/90086a4d-5da2-4625-919d-33ba19126b4e" /> |
| Autor                   | Valentina                  | 



### Revisión V1

| Criterio | Comentario | Realizado por | Solucionado |
|---|---|---|---|
| Completo | La historia contempla las funcionalidades necesarias para crear un ingrediente: diligenciar nombre, seleccionar tipo y unidad de medida, indicar disponibilidad, validar la información, evitar registros duplicados, guardar correctamente el ingrediente y cancelar la operación. | Valentina Jiménez | Sí |
| Consistente | Los criterios de aceptación son consistentes con el mockup, ya que este presenta los campos **Nombre, Tipo, Unidad de Medida**, la opción **Ingrediente disponible** y los botones **Cancelar** y **Crear Ingrediente**. Además, la regla de no permitir nombres duplicados es consistente con la necesidad de mantener un inventario sin registros repetidos. | Valentina Jiménez | Sí |
| Negociable | La historia define el objetivo y las condiciones necesarias para crear un ingrediente, pero aspectos como las opciones específicas de tipo, las unidades de medida disponibles y la presentación de los mensajes de validación pueden ser ajustados durante el desarrollo. | Valentina Jiménez | Sí |
| Valiosa | La historia genera valor para el chef ejecutivo porque permite incorporar nuevos ingredientes al inventario y mantener actualizada la información disponible para su utilización en las recetas. | Valentina Jiménez | Sí |
| Estimable | La historia tiene un alcance claro y delimitado: crear un ingrediente mediante un formulario con unos campos definidos y aplicar validaciones antes de guardarlo. Por lo tanto, es posible estimar el esfuerzo necesario para desarrollarla. | Valentina Jiménez | Sí |
| Pequeña | La historia se concentra exclusivamente en la creación de ingredientes. La consulta, edición y eliminación de ingredientes se encuentran contempladas en otras historias, por lo que puede desarrollarse de manera independiente. | Valentina Jiménez | Sí |
| Comprobable | Los criterios de aceptación permiten comprobar la obligatoriedad de los campos, las opciones de selección, la disponibilidad, las validaciones, la restricción de nombres duplicados, el registro exitoso y la cancelación. Se pueden definir casos de prueba para cada uno de estos escenarios. | Valentina Jiménez | Sí |