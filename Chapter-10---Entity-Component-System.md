# Entity Component System

## Object Oriented Approach
Tree based inherritence has some issues

## Component pattern
A game object has a list of components, Transform, and a name

A component can be abstract but contains logic with a wide hirearchy.
Some inherritence is allowed but try to limit it to 3 layers. This
however creates some memory fragmentation and causes cache misses.

## Data Oriented Design
The whole point of data oriented design is to break up components into logical groups.
All the data would be held in logical arrays.

Game Objects will have an id. 

## ECS
There is a better way with systems that can reuse the same components.
A physics system will work on rigid bodies and collieders for example.
Rendering will hold all the graphic components
AI will hold location data.

Java is a garbage collected language and causes some issue. 

## Comunication
When do you know when all components are connected together.
Ask if the scene is currently running.

If No
1. Create all GameObjects -> foreach::init
    - Add all components
2. Start all GameObjects -> foreach Component start()
    - Start Components
3. Run Scene

If Yes
1. Create GameObject
    - Add all components
2. Add GameObject to scene
    - Start GameObject


Create your GameObject
```java
package jade;

public class GameObject {

    private String name;
    private List<Components> components;
    public GameObject(String name) {
        this.name = name;
    }
}
```

Create an abstract component
```java
package jade;

public abstract class Component {

    public abstract void update(float deltaTime);
}
```

Now get components to your gameobject
```java
public <T extends Component> T getComponent(Class<T> componentClass) {
    for (Component component: components) {
        if (componentClass.isAssignableFrom(component.getClass())) {
            try {
                return componentClass.cast(component);
            } catch (ClassCastException e) {
                e.printStackTrace();
                assert false : "Error: Casting component.";
            }
        } 
    }

    return null;
}
```

And remove components from your components in GameObject
```java
public <T extends Component> void removeComponent(Class<T> componentClass) {
    for (int i = 0; i < components.size(); i++) {
        Commponent component = components.get(i);
        if (componentClass.isAssignableFrom(components.getClass())) {
            components.remove(i);
            return;
        }
    }
}
```

Add components to game object and give the component the game object.
```java
public void addComponent(Component component) {
    components.add(component);
    component.gameObject = this;
}
```

Now to fix the Component code and add a gameObject field.

```java
abstract Component {
    public GameObject gameObject = null;
    ...
}
```

The GameObject will have to have an update method taking deltaTime
```java
public void update(float deltaTime) {
    for (int i = 0; i < components.size(); i++) {
        components.get(i).update(deltaTime);
    }
}
```

The GameObject will also need a start method.
```java
public void start() {
    for (int i = 0; i <components.size(); i++) {
        components.get(i).start();
    }
}
```

Since the Component class was given a start method lets implement it as a concrete method to actually do something.
```java
abstract class Component {
    ...
    ...

    public void start() {
        // Left as an empty function and further logic will only need to
        // override the method. 
    }

    ...
}
```

Now to modify the Scene class

```java
package jade;

public abstract class Scene {
    ...
    private boolean isRunning = false;
    protected List<GameObject> gameObjects = new ArrayList<>();
    ...
    ...

    public void start() {
        // Called by the window object
        if (!isRunning) {
            for (GameObject gameObject: gameObjects) {
                gameObject.start();
            }
        }
    }

    public void addGameObjectToScene(GameObject gameObject) {
        // Called everytime an object is added to the scene.
        if (!isRunning) {
            gameObjects.add(gameObject);
        } else {
            gameObjects.add(gameObject);
            gameObject.start();
        }
    }

    ...
}
```

Now modify the Window class to start the scene

```java
package jade;

public class Window {
    
    ...
    ...

    public static void changeScene(int newScene) {
        switch (newScene) {
            case 0:
                currentScene = new LevelEditorScene();
                currentScene.init();

                // Starting the current Scene
                currentScene.start();
                break;
            case 1:
                currentScene = new LevelScene();
                currentScene.init();

                // Start the current Scene
                currentScene.start();
                break;
            ...
                ...
        }
    }

    ...
}
```
Now lets go into the level editor scene and create a GameObject
```java
package jade;

public class LevelEditorScene {
    ...

    GameObject testObject;

    ...
    // Modify the init method and construct the testObject
    @Override
    public void init() {
        this.testObject = new GameObject("Test Object");
        ...
        ...
    }
}
```

Now lets start creating some components in a components package by starting with a sprite renderer.

```java
package components;

public class SpriteRenderer extends Component {

    private boolean firstTime = true;

    @Override
    public void start() {
        System.out.println("I am starting");
    }

    @Override
    public void update(float deltaTime) {
        // Give it something to update
        if (firstTime) {
            System.out.println("I am updating");
            firstTime = false;
        }
    }   
}
```

Since we have an example ```Component``` lets go back to the ```LevelEditorScene``` and add it to the ```testObject```
```java
package jade;

public class LevelEditorScene {

    ...

    @Override
    public void init() {
        System.out.println("Creating 'test' Object");
        this.testObject = new GameObject("Test Object");
        this.testObject.addComponent(new SpriteRendere());
        this.addGameObjectToScene(this.testObject);

        ...
        ...
    }

    @Override
    public void update(float deltaTime) {
        ...
        ...
        if (firstTime) {
            // Create A second test Object
            GameObject gameObject = new GameObject("Game Test 2");
            gameObject.addComponent(new SpriteRenderer());
            this.gameObjects.add(gameObject);
        
            firstTime = false;
        }
        

        for (GameObject gameObject: this.gameObjects) {
            gameObject.update(deltaTime);
        }
    }
}

```
Lastly the ```GameObject``` needs to initilize its components.

```java
public class GameObject {
    
    ...

    public GameObject(String name){
        ...
        this.components = new ArrayList<>();
    }
}
```

So for a recap, We created an  ```abstract Component``` and a ```GameObject``` class. We created a basic component that lets you know when it starts and that it updates. 

To Rehash lets create one more ```Component```
```java
package components;

public class FontRenderer extends Component {



    @Override
    public void start() {
        if (gameObject.getComponent(SpriteRenderer.class) != null) {
            System.out.println("Found Font Renderer");
        }
    }

    @Override
    public void update(float deltaTime) {

    }
}
```

And lets add it to the ```LevelEditorScene```

```java
package jade;

public class LevelEditorScene extends Scene {

    ...
    ...

    @Override
    public void init() {
        ...
        this.testObject.addComponent(new FontRenderer());
        ...
    }
}

