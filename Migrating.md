##r11 → r12 (dev)

- `WHS.World` `.setScene()` is now `.importScene()`
- (`WHS.Shape`, `WHS.Light`, `WHS.Camera`)
   - `.setNative()` removed. Use `.native = myMesh` instead.
   - `.getNative()` removed. Use `.native` instead.
   - `.getParent()` removed. Use `.parent` instead.
   - `.setParams()` removed. Use `.params = {}` instead.  
   - `.copy()` removed. Use `.copy = {}` instead.