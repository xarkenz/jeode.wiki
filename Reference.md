This reference contains the accessible resources for the Jeode Engine which can be used in user scripts.

# Global class `Jeode`

The base class for the library, serving as the fundamental game class as well as a namespace for other classes and utilities in Jeode.

User-created game classes should extend this class and call `super()` in their constructor. For example:

```javascript
class MyGame extends Jeode {
    constructor() {
        super();
        ...
    }
    ...
}
```

### Classes

| Class | Description |
| :--- | :--- |
| `Jeode.Controller` | The base class for controllers, which run particular aspects of a game. |
| `Jeode.Entity` | The wrapper class representing a single entity in a game. |
| `Jeode.controllers.Physics` | The controller for game physics. |

### Static properties

| Property | Description |
| :--- | :--- |
| `Jeode.attribute.count` | The current number of attributes created through `Jeode.attribute()`. |
| `Jeode.attributes.ACTION_MOUSE_MOVE` |  |
| `Jeode.attributes.ACTION_MOUSE_DOWN` |  |
| `Jeode.attributes.ACTION_MOUSE_UP` |  |
| `Jeode.attributes.APPEARANCE_2D` |  |
| `Jeode.attributes.APPEARANCE_3D` |  |
| `Jeode.attributes.GRAVITY` |  |
| `Jeode.attributes.HEALTH` |  |
| `Jeode.attributes.MASS` |  |
| `Jeode.attributes.POSITION` |  |
| `Jeode.attributes.VELOCITY` |  |

### Static methods

| Method | Description |
| :--- | :--- |
| `Jeode.attribute()` | Creates a new entity attribute and returns the attribute ID. |
| `Jeode.behavior(...attributes)` | Generates an `Int32Array` representing a combination of the provided attributes, referred to as a behavior. |
| `Jeode.behavior.set(behavior, attribute, value)` | Sets whether `attribute` is enabled in `behavior`. |
| `Jeode.behavior.has(behavior, attribute)` | Returns `true` if `attribute` is enabled in `behavior`. |
| `Jeode.behavior.fits(behavior, desired)` | Returns `true` if every attribute enabled in `desired` is also enabled in `behavior`. |

### Constructor

| Constructor | Description |
| :--- | :--- |
| `new Jeode()` | Constructs and initializes a Jeode game. |

### Instance properties

| Property | Description |
| :--- | :--- |
| `Jeode.prototype.element` | The HTML element used by the game for rendering. |
| `Jeode.prototype.height` | The height, in pixels, of the game viewport. |
| `Jeode.prototype.running` | `true` if the game is currently being `run()`, `false` otherwise. |
| `Jeode.prototype.time` | The amount of time, in seconds, since the time origin. |
| `Jeode.prototype.width` | The width, in pixels, of the game viewport. |

### Instance methods

| Method | Description |
| :--- | :--- |
| `Jeode.prototype.attachController(controller)` | Attaches `controller` to the game. |
| `Jeode.prototype.createEntity()` | Creates a new entity and returns a corresponding `Jeode.Entity`. |
| `Jeode.prototype.destroyEntity(entity)` | Destroys the entity with ID `entity` and all associated attributes. |
| `Jeode.prototype.detachController(type)` | Detaches the controller of class `type` from the game, if it is found. |
| `Jeode.prototype.getAttribute(entity, attribute)` | Returns the data for the `attribute` associated with the entity with ID `entity`, or `undefined` if the entity does not have that attribute. |
| `Jeode.prototype.getController(type)` | Returns the controller of class `type`, or `undefined` if no such controller exists. |
| `Jeode.prototype.getEntity(entity)` | Takes an entity ID and returns a corresponding `Jeode.Entity`. |
| `Jeode.prototype.queryEntities(behavior)` | Returns an iterator of each `Jeode.Entity` whose behavior fits `behavior`. |
| `Jeode.prototype.removeAttribute(entity, attribute)` | Removes an `attribute` from the entity with ID `entity`. |
| `Jeode.prototype.run()` | Runs the game in parallel with the current execution. |
| `Jeode.prototype.setAttribute(entity, attribute, data)` | Sets the data for the `attribute` associated with the entity with ID `entity`. |