Now that we have a player, and terrain to place them on, let's add grass.

## What do we need?

WhitestormJS has a built-in function for adding grass: `addGrass`. It automatically adds grass sprites to some places on the ground.

Here is example of using it:

```javasript

  var grasscoords = []; // Grass coordinates array.

  for (var x = 0; x < 15; x++) { // Generate some coords values for points.
    for (var y = 0; y < 10; y++) {
      grasscoords.push({
        x: x,
        y: y
      });
    }
  }
  // GAME is an instance of WHS.init
  GAME.addGrass(GAME.ground, {
    coords: grasscoords // Grass places on terrain.
  });

```

**Syntax:**

```

[WHS app object].addGrass([WHS terrain object], [@options]);

```

`@options`:
 - coords - array of coordinates {x:-, y:-}

![Grass](http://4.1m.yt/HC2hD7rRw.png)