## Glosario de conceptos

| Concepto | Descripción | Observaciones |
|----------|-------------|---------------|
| Receta | Preparación culinaria que gestiona el chef ejecutivo en CookHub. Representa un plato del recetario e incluye la información necesaria para prepararlo, como su descripción, tiempo de preparación, dificultad y número de porciones. | Es una de las dos entidades principales del sistema. |
| Ingrediente | Insumo culinario que forma parte del inventario que gestiona el chef ejecutivo. Cada ingrediente tiene características propias como su tipo, unidad de medida y disponibilidad, y puede ser designado como ingrediente principal de una o varias recetas. | Es una de las dos entidades principales del sistema. |
| nombre (Receta) | Denominación con la que se identifica la receta dentro del recetario. | |
| descripción | Texto que detalla en qué consiste la receta o cómo se prepara. | |
| tiempo de preparación | Duración estimada que toma preparar la receta. | Pendiente confirmar con el cliente la unidad (minutos u horas). |
| dificultad | Nivel de complejidad para preparar la receta. | Pendiente confirmar si tiene valores fijos (fácil, media, difícil) o es texto libre. |
| porciones | Cantidad de raciones que rinde la receta. | Valor numérico entero. |
| nombre (Ingrediente) | Denominación con la que se identifica el ingrediente dentro del inventario. | |
| tipo | Clasificación a la que pertenece el ingrediente (por ejemplo: lácteo, carne, vegetal). | Pendiente confirmar si es lo mismo que "categoría" del reporte. |
| unidad de medida | Unidad en la que se cuantifica el ingrediente (por ejemplo: gramos, litros, unidades). | |
| disponibilidad | Indica si el ingrediente está disponible o no para ser usado en recetas. | Pendiente confirmar si es un valor sí/no o expresa una cantidad. |
| tiene como principal (Receta – Ingrediente) | Asociación que vincula una receta con el ingrediente que constituye su componente principal. Una receta tiene un (1) ingrediente principal, y un ingrediente puede ser el principal de cero o muchas (0..*) recetas. | Es la única relación del modelo conceptual. |