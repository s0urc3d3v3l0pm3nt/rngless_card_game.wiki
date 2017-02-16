Packing textures is required if they are going to be loaded into the game in one call.
It is easy to do in java with the TexturePacker class provided by libgdx.

```java
TexturePacker.process("Input Directory", "Output Directory", "Pack File Name (No File Extension)")
```