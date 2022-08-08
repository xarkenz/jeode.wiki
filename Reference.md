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
| `Jeode.Controller` | Base class for controllers, which run particular aspects of a game. |
| `Jeode.Entity` | Wrapper class representing a single entity in a game. |
| `Jeode.controllers.Physics` | Controller for game physics. |

### Static methods

| Method | Description |
| :--- | :--- |
| `Jeode.attribute()` | Creates a new entity attribute and returns the attribute ID. |
| `Jeode.behavior(...attributes)` | Generates an `Int32Array` representing a combination of the provided attributes, referred to as a behavior. |
| `Jeode.behavior.set(behavior, attribute, value)` | Sets whether `attribute` is enabled in `behavior`. |
| `Jeode.behavior.has(behavior, attribute)` | Returns `true` if `attribute` is enabled in `behavior`. |
| `Jeode.behavior.fits(behavior, desired)` | Returns `true` if every attribute enabled in `desired` is also enabled in `behavior`. |