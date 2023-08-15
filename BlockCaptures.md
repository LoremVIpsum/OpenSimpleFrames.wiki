# What is a block capture?
A block capture is my way of telling Minecraft how a frame should look, whilst still being able to retain frame properties.

A BlockCapture is constructed using a base model, the block the base model is of and a "method" of interpreting this capture, for example, within the `FrameSlabBlock` class the block captured is defined as `new BlockCapture("block/framed_slab_top",this,"slab")`

Block capture methods are defined in `FakeryBakery` and are selected in the `BlockModelsMixin` as of now they are hardcoded.

# Why do blocks need methods?
In minecraft, models are loaded with a texture already applied to them, this is not an easy thing to change and as such we need to reapply model logic so that the new texture loads correctly, in some blocks cases, we also need to change the model based on states (like the chest switching to a single, left or right model)

