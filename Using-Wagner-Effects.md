Using [Wagner](https://github.com/spite/Wagner) effects with WhitestormJS is incredibly simple:
```javascript
GAME.motionBlurEffect = GAME.addWagner(WAGNER, "motionBlurPass", {}).apply();
```
`GAME` is an instance of `WHS.init`, while `WAGNER` is the Wagner library. `GAME.addWagner`'s second parameter is any of the following effects:

- `zoomBlurPass`
- `multiPassBloomPass`
- `vignettePass`
- `directionalBlurPass`
- `motionBlurPass`
- `ASCIIPass`
- `dotScreenPass`
- `fxaaPass`
- `chromaticAberrationPass`
- `dirtPass`
- `edgeDetectionPass`
- `highPassPass`
- `grayscalePass`
- `halftonePass`
- `invertPass`

`GAME.addWagner`'s third parameter is an optional parameter, used for any effect parameters.