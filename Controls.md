WhitestormJS supports orbit controls and FPS controls by default; if you're not satisfied with these, you could define your own.

To use orbit controls in a game, call `GAME.OrbitControls()`, with `GAME` being an instance of `WHS.init`.

To use FPS controls in a game, call `GAME.MakeFirstPerson(GAME.object, PointerLockControls, "#blocker")`, with `GAME` being an instance of `WHS.init`, `GAME.object` being a Whitestorm object, `PointerLockControls` being a pointer lock controls object, and the final parameter being a jQuery selector for a blocker `div` element.