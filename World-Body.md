# Oimo.js Body
The body object is the base class for all other shapes. It handles body position, type, mass, collision, whatever.
## Construction
`new OIMO.Body({type: type, mass: 5, friction: 0.8, restitution: 0.3, pos: [0, 0, 0], move: true, world: world});`  
Creates a new body with the specified parameters.

<b>Parameters:</b>
- `type` is the type of body, defined as a string and paired with the `size` parameter (see the shapes for info);
- `mass` is the mass of the body;
- `friction` is the friction on contact of the body;
- `restitution` is the bounciness of the body;
- `pos` is the position of the body, an array of 3 elements specifying x, y and z axis alignement, respectively;
- `move` is the body state, either dynamic (`true`) or static (`false`);
- `world` is the world it's added to.