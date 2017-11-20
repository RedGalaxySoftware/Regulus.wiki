# Hello world example
In this page I'll explain how to make a simple setup.

In most physics engines there is a world containing all bodies and constraints, and in Regulus' case: forcefields.
To create that world you have to create an instance of `Regulus.World`.

```javascript
var world = new Regulus.World();
```
Your world is now created. Let's make your world visible in HTML!

You can render your world on a canvas using a built in renderer, but first we need a canvas so add this to your html:
```html
<!-- I always use this values for width and height. -->
<canvas width="800" height="600" id="canvas" />
```

If we want to render on that canvas we need a renderer. In regulus there are two classes that can render:
* `Regulus.Renderer`
* `Regulus.WorldRenderer`

`Regulus.Renderer` provides functions to render shapes, vectors and other utilities, but not a function that renders a whole world. `Regulus.WorldRenderer` provides functions to render the world, using the `Regulus.Renderer` class. That's why there are two render classes. So, find our canvas and create the world renderer:

```javascript
var canvas = document.getElementById( "canvas" );
var renderer = new Regulus.WorldRenderer( canvas );
```

Nice, you created a renderer. The next step is to make the physics engine running by using `setInterval`:

```javascript
// Make the interval run at 60 frames per second.
var FPS = 60;
setInterval( function() {
    // Here comes your code that runs every frame.
}, 1000 / FPS );
```

Ok, you now have three things:
* A world
* A renderer
* An interval that runs on 60 fps

But you don't have combined those three things. To combine them, we have to do two things every frame:
* Make the world do the physics.
* Make the renderer render the world.

Doing those two steps is quite simple:
* The world does the physics when you call `world.physics();`.
* The renderer renders a world when you call `renderer.render( world );`.

So our interval function becomes:

```javascript
// Make the interval run at 60 frames per second.
var FPS = 60;
setInterval( function() {
    // Do the physics
    world.physics();
    
    // Render the world
    renderer.render( world );
}, 1000 / FPS );
```

Since the renderer is already linked to a canvas, you don't have to add that canvas as argument in the render function.

Congratulations, you have finished your setup!

Wait... There is nothing in the world. You have to add some bodies.

A body consists of a shape, and a huge set of properties. Before you can create one, you have to define a shape.

There are four types of shapes:
* Circles ( Most area in less circumference )
* Polygons ( Set of vertices defining polygons )
* Infinite Planes ( Integral of a linear function )
* Infinite Bars ( Extend of a linear function )

Let's make a floor with an infinite plane.

Making a body in the world consists of three steps:

```javascript
// 1: Make a shape for the body
// The Math.PI tells that the normal of the plane is pointing upwards. It is the angle from down in radians, so using 0 makes a ceiling.
var plane = new Regulus.InfinitePlane( Math.PI );

// 2: Make the body using the shape
var planeBody = new Regulus.Body( plane, {
    // Here you can define a lot of properties
    // Note that the floor should be static
    static: true,

    // Add the floor at the bottom of the canvas.
    // Note that the renderer locates [ 0, 0 ] at the center of the canvas.
    position: [ 0, 250 ]
} );

// 3: Add the body to the world
// The world.bodies property is a simple array, so use world.bodies.push to add the body to the world.
world.bodies.push( planeBody );
```

Your result is showing a floor at the bottom. If not, you did something wrong.

Let's add another dynamic body:

```javascript
// 1: Make a shape for the body
// 30 is the radius of the circle.
var circle = new Regulus.Circle( 30 );

// 2: Make the body using the shape
// No properties are required to add the circle add [ 0, 0 ], being dynamic.
var circleBody = new Regulus.Body( circle );

// 3: Add the body to the world
world.bodies.push( circleBody );
```

Congratulations! You've created your setup, and it should work now.