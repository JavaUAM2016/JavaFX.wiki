##La clase de aplicaciones JavaFX

Una aplicación JavaFX necesita una clase que lo lance primero. 

Esta clase tiene que extender la clase **javafx.application.Application** que es una clase estándar en Java desde Java 8.

Ejemplo:

```java
package mx.edu.uam.demo.javafx.ejemplo1;

import javafx.application.Application;

public class MyFxApp extends Application {

}
```

###Implementing start()

Todas las subclases de JavaFXApplication deben implementar el metodo abstracto start() de la clase Application

El metodo start() es llamado cuando la aplicacion JavaFX se inicia

Continuando con el ejemplo  :computer: 

```java
package mx.edu.uam.demo.javafx.ejemplo1;

import javafx.application.Application;
import javafx.stage.Stage;

public class MyFxApp extends Application {

    @Override
    public void start(Stage primaryStage) throws Exception {
        primaryStage.setTitle("My First JavaFX App");

        primaryStage.show();
    }

}
```

El método start () toma un único parámetro de tipo ***Stage***. El *stage* es donde se muestran todas las partes visuales de una aplicación JavaFX. El objeto Stage, se crea automáticamente en tiempo de ejecución de JavaFX.

El ejemplo anterior establece un título en el *stage* luego llama al metodo show(). 

Eso hará que la aplicación JavaFX haga visible en una ventana con el título visible en la barra superior de la ventana.

Si usted no llama show () en el objeto *stage*, no sera visible. no se abre ninguna ventana. En caso de que su aplicación JavaFX no se hace visible cuando se inicia.

![](http://tutorials.jenkov.com/images/java-javafx/your-first-javafx-application-1.png)

###Adding a main() Method

En realidad se puede iniciar una aplicación JavaFX sin un método main(). 

Pero, si quieres pasar parámetros de línea de comandos de la aplicación es necesario añadir un método main (). 

En general es preferible añadir un método main (), ya que hace que sea más explícito que el main lanza la aplicación.


Ejemplo:

```java
package mx.edu.uam.demo.javafx.ejemplo1;

import javafx.application.Application;
import javafx.stage.Stage;

public class MyFxApp extends Application {

    @Override
        public void start(Stage primaryStage) throws Exception {
        primaryStage.setTitle("My First JavaFX App");

        primaryStage.show();
    }
    
    public static void main(String[] args) {
        Application.launch(args);
    }
    

}
```

Como se puede ver, el método main () llama al [método estático](http://link) main con los parámetros de línea de comandos. El método main() es un método estático se encuentra en la clase Application. Este método pone en marcha el motor de ejecución de JavaFX JavaFX y su aplicación.

El método main() detecta a partir del cual la clase se le llama, por lo que no tiene que decirle explícitamente lo que la clase para poner en marcha.

Eso es realmente todo lo que se necesita para crear una aplicación JavaFX. Es bastante simple, ¿verdad? Ahora ya está listo para empezar a jugar con JavaFX!

Aquí está una captura de pantalla de la ventana que se abre como resultado de la ejecución de la citada solicitud de JavaFX:



###Adding a Scene

The previous JavaFX examples only open a window, but nothing is displayed inside this window. To display something inside the JavaFX application window you must add a Scene to the Stage object. This is done inside the start() method.

All components to be displayed inside a JavaFX application must be located inside a scene. The names for "stage" and "scene" are inspired by a theater. A stage can display multiple scenes, just like in a theater play. Similarly, a computer game could have a menu scene, a game scene, a game over scene, a high score scene etc.

Here is an example of how to add a Scene object to the Stage along with a simple Label:

```java
package mx.edu.uam.demo.javafx.ejemplo1;

import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.stage.Stage;

public class MyFxApp extends Application {

    @Override
    public void start(Stage primaryStage) throws Exception {
        primaryStage.setTitle("My First JavaFX App");
        
        Label label = new Label("Hello World, JavaFX !");
        Scene scene = new Scene(label, 400, 200);
        primaryStage.setScene(scene);
        
        primaryStage.show();
    }

    public static void main(String[] args) {
        Application.launch(args);
    }
}
```

Three lines have been added to this example. First a Label object is created. Then a Scene object is created, passing the Label as parameter along with two parameters representing the width and height of the scene.

The first parameter of the Scene constructor is the root element of the scene graph. The scene graph is a graph like object structure containing all the visual components to be displayed in the JavaFX application - for instance GUI components.

The width and height parameters sets the width and height of the JavaFX window when it opened, but the window can be resized by the user.

Here is how the opened window looks with the Scene and Label added:

A JavaFX application window with a Scene set.

![](http://tutorials.jenkov.com/images/java-javafx/your-first-javafx-application-2.png)