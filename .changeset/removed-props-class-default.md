---
'@react-three/fiber': patch
---

Reset a removed prop to its class default on materials, geometries and lights. Their constructors take arguments, so the reset wrote a literal `0` instead: a removed `color` turned black, a removed `opacity` made the material invisible and a removed `visible` kept a light hidden.
