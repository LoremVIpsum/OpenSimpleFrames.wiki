# Method 1: `extends FrameBlock`
The simplest way to add a new frame is to simple extend the normal `FrameBlock`, as seen in [`FramePanelBlock`](https://github.com/LoremVIpsum/OpenSimpleFrames/blob/main/src/main/java/com/loremv/simpleframes/blocks/FramePanelBlock.java) using this method, the only additional thing you have to do is, when declaring the block, specify a model to use.

e.g `public static final FramePanelBlock FRAME_PANEL_BLOCK = new FramePanelBlock("block/framed_panel");`

where block/framed_panel is a model created any usual way and exported as json to the normal location, you will still need a blockstate.

# Method 2: Manual registration

some blocks can't extend the default FrameBlock, instead for these blocks as seen in [`FrameSlabBlock`](https://github.com/LoremVIpsum/OpenSimpleFrames/blob/main/src/main/java/com/loremv/simpleframes/blocks/FrameSlabBlock.java) we can manually register the frame as a frame using:

```java
setDefaultState(getStateManager().getDefaultState().with(FrameBlockUtils.TEXTURE_ID,0));
SimpleFrames.STORAGE.REGISTRY.add(new BlockCapture("block/framed_slab_block",this,"slab"));
SimpleFrames.STORAGE.REGISTRY.add(new BlockCapture("block/framed_slab_top",this,"slab"));
```
in the normal constructor. In this example a slab actually has two models and as such needs to use the "slab" BlockCapture (see the wiki page)

# Method 3: Model Ideas
please see the page on ModelIdeas and how they work for further information
Frames with no standard models like the SpikeBlock mean that even "illegal" shapes can be used as frames, they are registered almost the same way as method two, but with additonal declarations for what idea is used - they used "static-idea" instead of any other capture type.

```java
setDefaultState(getStateManager().getDefaultState().with(FrameBlockUtils.TEXTURE_ID,0));
SimpleFrames.STORAGE.REGISTRY.add(new BlockCapture("cobblestone",this, "static-idea").withPromisedIdea("SPIKE4"));
```