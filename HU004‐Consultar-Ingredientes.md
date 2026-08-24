| Identificador | HU004 |
|---|---|
| Nombre | Consultar ingredientes |
| Descripción | Como chef ejecutivo, quiero visualizar el listado de ingredientes ordenado alfabéticamente, mostrando nombre, tipo, unidad de medida y disponibilidad, para consultar y administrar el inventario. |
| Criterios de aceptación | * Al acceder a la sección **Gestión de Ingredientes**, se debe mostrar el listado de ingredientes registrados.<br><br>* Los ingredientes deben mostrarse ordenados alfabéticamente por **nombre**.<br><br>* Cada ingrediente debe mostrar su **nombre, tipo, unidad de medida y estado de disponibilidad**.<br><br>* La disponibilidad debe mostrarse de forma clara, indicando si el ingrediente está **disponible o no disponible**.<br><br>* El listado debe mostrar la cantidad de **recetas asociadas** a cada ingrediente.<br><br>* Para cada ingrediente debe estar disponible la acción de **editar**.<br><br>* La acción de **eliminar** debe estar disponible únicamente para ingredientes que no estén asociados a ninguna receta, de acuerdo con las reglas del sistema.<br><br>* La pantalla debe permitir acceder a la opción **Nuevo Ingrediente** para registrar un nuevo ingrediente. |
| Mockups | <img alt="imagen" src="https://github.com/user-attachments/assets/ab3c8272-eb5f-4a29-a0a6-1b40255f181c" /><br><br><img alt="imagen" src="https://github.com/user-attachments/assets/2bcf2678-37f3-44c4-9e0f-4f06e1ad628e" /> <br><br> Corrección <img alt="imagen" src="https://github.com/user-attachments/assets/fbf7f04b-3be2-4d9a-8eaa-bd46fd4acb2b" />


|
| Autor                   | Valentina                  | 


### Revisión

| Criterio | Comentario | Realizado por | Solucionado |
|---|---|---|---|
| Completo | La historia cubre las funcionalidades principales de consulta de ingredientes: listado, orden alfabético, información del ingrediente, disponibilidad, recetas asociadas y acceso a la creación de ingredientes. Sin embargo, debe verificarse que las acciones de editar y eliminar estén contempladas de acuerdo con las reglas definidas en HU006. | Valentina Jiménez | No |
| Consistente | Existe una inconsistencia entre el criterio de aceptación que indica que los ingredientes deben estar ordenados alfabéticamente y el mockup, donde aparecen en el orden **Pollo, Arroz, Tomate, Queso, Pasta**, que no corresponde a un orden alfabético. Además, el mockup permite eliminar ingredientes aunque algunos tienen recetas asociadas, lo cual contradice la restricción establecida en HU006. | Valentina Jiménez | No |
| Negociable | Los criterios de aceptación definen qué información debe visualizarse y qué acciones deben estar disponibles, pero pueden ajustarse durante el desarrollo de acuerdo con las reglas del sistema y las necesidades del producto. | Valentina Jiménez | Sí |
| Valiosa | La historia genera valor para el chef ejecutivo porque permite consultar rápidamente el inventario de ingredientes, conocer su disponibilidad y revisar cuántas recetas utilizan cada ingrediente. | Valentina Jiménez | Sí |
| Estimable | La historia tiene un alcance claro y acotado: consultar el listado de ingredientes y sus principales atributos, junto con las acciones relacionadas. Por lo tanto, el esfuerzo de desarrollo puede estimarse. | Valentina Jiménez | Sí |
| Pequeña | La historia se concentra en la consulta y visualización del listado de ingredientes. Las funcionalidades de creación y eliminación se encuentran especificadas en historias independientes, por lo que puede desarrollarse de manera separada. | Valentina Jiménez | Sí |
| Comprobable | Los criterios de aceptación permiten verificar la funcionalidad mediante casos de prueba, incluyendo el orden alfabético, los datos mostrados, la disponibilidad, el número de recetas asociadas y el acceso a las acciones de gestión. Se debe corregir primero la inconsistencia del orden mostrado en el mockup y la regla de eliminación. | Valentina Jiménez | No |

##Revisión v2
### Revisión V2

| Criterio | Comentario | Realizado por | Solucionado |
|---|---|---|---|
| Completo | La historia cubre las funcionalidades necesarias para consultar el inventario: listado de ingredientes, orden alfabético, nombre, tipo, unidad de medida, disponibilidad, número de recetas asociadas y acceso a la creación de nuevos ingredientes. También contempla las acciones de edición y eliminación de acuerdo con las reglas del sistema. | Valentina Jiménez | Sí |
| Consistente | El mockup ahora muestra los ingredientes ordenados alfabéticamente y la eliminación está habilitada únicamente para el ingrediente que no tiene recetas asociadas, lo cual es consistente con HU006. | Valentina Jiménez | Sí |
| Negociable | La historia define la información y funcionalidades necesarias para consultar el inventario, pero los detalles de presentación de las acciones pueden ajustarse durante el desarrollo siempre que se mantenga el objetivo de la historia. | Valentina Jiménez | Sí |
| Valiosa | La historia genera valor para el chef ejecutivo porque permite consultar rápidamente los ingredientes disponibles, conocer sus características y verificar cuántas recetas están asociadas a cada uno, facilitando la administración del inventario. | Valentina Jiménez | Sí |
| Estimable | La historia tiene un alcance claro y delimitado, centrado en la consulta y gestión básica del listado de ingredientes, por lo que el esfuerzo necesario para desarrollarla puede estimarse. | Valentina Jiménez | Sí |
| Pequeña | La historia se concentra en la visualización y consulta del listado de ingredientes. La creación y eliminación de ingredientes cuentan con historias independientes, por lo que la funcionalidad puede desarrollarse de manera independiente. | Valentina Jiménez | Sí |
| Comprobable | Los criterios de aceptación permiten comprobar el orden alfabético, los datos mostrados, la disponibilidad, el número de recetas asociadas y las acciones disponibles. También puede verificarse que la eliminación solo sea posible cuando el ingrediente no esté asociado a ninguna receta. Se debe aclarar la condición que deshabilita la edición de Tomate. | Valentina Jiménez | No |