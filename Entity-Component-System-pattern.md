The [Entity-Component-System pattern](https://en.wikipedia.org/wiki/Entity_component_system) is an architectural pattern for decoupling different aspects of your game. mini2Dx provides access to this pattern via integration with the [artemis-odb framework](https://github.com/junkdog/artemis-odb).

Introduction
------------------------------

See [artemis-odb wiki](https://github.com/junkdog/artemis-odb/wiki/Introduction-to-Entity-Systems).

Set Up
------------------------------

**Requires mini2Dx 1.2.0 or above**

If you included Artemis during setup via the Project Generator (it is included by default), you're ready to go.

If not, you need to add the following dependency to your core project.

```gradle
compile "org.mini2Dx:mini2Dx-artemis-odb:$mini2DxVersion"
```

mini2Dx-artemis-odb
------------------------------

mini2Dx-artemis-odb provides several classes to integrate artemis-odb with mini2Dx. Of course you can use existing artemis classes; the following provide capability for mini2Dx concepts such as interpolating and rendering.

* [MdxWorld](http://mini2dx.org/javadoc/1.2.0/com/artemis/MdxWorld.html)
* [InterpolatingEntitySystem](http://mini2dx.org/javadoc/1.2.0/com/artemis/system/InterpolatingEntitySystem.html)
* [RenderingEntitySystem](http://mini2dx.org/javadoc/1.2.0/com/artemis/system/RenderingEntitySystem.html)

Note: Any systems extending RenderingEntitySystem should be added last to the World Configuration.

Example
------------------------------

We'll create a Component to store the position all of Entities.

```java
public class Position extends Component {
   private CollisionPoint point;

   public Position() {
      point = new CollisionPoint();
   }

   public CollisionPoint getPoint() {
      return point;
   }
}
```

Next let's make a System that matches all Entities with Position components and moves them across the screen by 4 pixels each update.

```java
@Wire
public class MoveEntitySystem extends InterpolatingEntitySystem {
   private ComponentMapper<Position> positionMapper;

   public MoveEntitySystem() {
      super(Aspect.all(Position.class));
   }

   @Override
   protected void update(Entity e, float delta) {
      Position position = positionMapper.get(e);
      position.getPoint().preUpdate();
      position.getPoint().add(4f, 0f);
   }

   @Override
   protected void interpolate(Entity e, float alpha) {
      Position position = positionMapper.get(e);
      position.getPoint().interpolate(null, alpha);
   }
}
```

Next create a World that contains our MoveEntitySystem.

```java
WorldConfiguration worldConfiguration = new WorldConfiguration();
worldConfiguration.setSystem(new MoveEntitySystem());
MdxWorld world = new MdxWorld(worldConfiguration);
```

Next create an Entity with the Position component.

```java
Entity entity = world.createEntity();
entity.edit().add(new Position());
```

Finally, let's update, interpolate and render the World.

```java
public void update(float delta) {
   world.setDelta(delta);
   world.process();
}

public void interpolate(float alpha) {
   world.setAlpha(alpha);
   world.interpolate();
}

public void render(Graphics g) {
   world.render(g);
}
```