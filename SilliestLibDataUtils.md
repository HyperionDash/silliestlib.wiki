## Standalone block models
These are standalone versions of models from the BlockFamilyProvider, rarely useful outside of specific circumstances, but i decided to include it anyways, all of the standalone block models have similar formatting in your ModelProvider Datagen.
```java
SilliestLibDataUtils.createStandaloneSlab(ExampleBlocks.EXAMPLE_SLAB, Blocks.EXAMPLE, blockModelGenerators);
```
Or alternatively, with a static import of `SilliestLibDataUtils`, you can do it like this.
```java
import static net.hyper.silliestlib.utils.SilliestLibDataUtils.*;
```
```java
createStandaloneSlab(ExampleBlocks.EXAMPLE_SLAB, Blocks.EXAMPLE, blockModelGenerators);
```

## createTrivialCubeWithItemModel
The `createTrivialCube()` method no longer generates an item model, so ive added a method that does the same, while generating a simple item model.
```java
createTrivialCubeWithItemModel(ExampleBlocks.EXAMPLE, blockModelGenerators);
```