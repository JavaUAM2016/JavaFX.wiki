##Creación de un ImageView


El constructor de la clase ImageView necesita una instancia de un javafx.scene.image.Image como parámetro. 

El objeto de imagen representa la imagen que se muestra el control ImageView.

Aquí es un ejemplo de JavaFX ImageView de instancias:

```java
entrada = new FileInputStream FileInputStream ( "resources / images / iconmonstr-casa-6-48.png");
image image = nueva imagen (entrada);
ImageView ImageView imageView = nuevo (imagen);
```

En primer lugar se crea un FileInputStream  que apunte al archivo de imagen de la imagen para mostrar.

En segundo lugar se crea una instancia de la imagen, pasando el FileInputStream como parámetro al constructor de imagen. De esta manera la clase Image sabe dónde cargar el archivo de imagen.

En tercer lugar se crea una instancia ImageView, pasando la instancia imagen como parámetro al constructor ImageView.

##La adición de un ImageView al escenario gráfico

Para hacer el ImageViewl visible debe añadirlo al escenario gráfico. Esto significa añadir a un objeto de la escena. Desde ImageView no es una subclase de javafx.scene.Parent que no se puede añadir directamente a la escena grahp. Debe ser anidado dentro de otro componente, por ejemplo un componente de diseño.

Este es un ejemplo que se conecta un ImageView JavaFX al escenario gráfico anidando dentro de un componente de diseño HBox:



