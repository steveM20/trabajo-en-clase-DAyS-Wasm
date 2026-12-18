En el archivo README.md del repositorio, agrega una sección titulada "Preguntas de cierre" y responde de forma clara las siguientes preguntas:
1.¿Qué componente administra la variable energia? ¿Por qué el hijo no la modifica directamente?
el componente que administra la variable energia es el componente mascotaPlanner, ya que es el encargado de mantener el estado de la aplicación y 
controlar cómo se modifica la energía. El hijo no modifica directamente la variable energia para mantener una separación de responsabilidades y 
evitar efectos secundarios no deseados. Esto permite que el padre tenga control total sobre cómo y cuándo se actualiza la energía, 
asegurando que cualquier cambio sea consistente y predecible.

2.¿Por qué en el padre se escribe AlJugar="RestarEnergia" y no AlJugar="RestarEnergia()"?
porque en este componente se está pasando una referencia al método RestarEnergia para que el padre pueda invocarlo cuando sea necesario, en lugar 
de ejecutarlo inmediatamente. Al escribir AlJugar="RestarEnergia", se indica que se desea pasar la función como un delegado, 
permitiendo que el evento AlJugar del hijo llame a RestarEnergia en el contexto del padre cuando ocurra la acción correspondiente.

3.¿Qué tipo de dato viaja del hijo al padre en este ejercicio? ¿Dónde se declara ese tipo?
el evento AlJugar del hijo envía un tipo de dato Action al padre, que es un delegado que representa un método que no tiene parámetros y
no devuelve ningún valor.

4.Si quisieras que el botón Jugar restara 2 de energía en lugar de 1, ¿qué cambiarías y en qué archivo?
tocaría cambiar el valor que se resta en el método RestarEnergia, modificando la línea donde se decrementa la energía de 1 a 2, 
asegurando que al invocar este método desde el evento AlJugar del hijo, se reste la cantidad deseada de energía.
