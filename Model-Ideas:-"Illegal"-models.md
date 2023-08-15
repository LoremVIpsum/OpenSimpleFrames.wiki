# What is a `ModelIdea`?
A model idea is a term I use to define a model that would be otherwise impossible to make in a conventional block modelling tool, this is usually due to shapes with multiple axis of rotation (like `FrameSpikeBlock`) or generally geometrically complex shapes. ModelIdeas are *theoretically* not hard coded as long as you register your model idea to `ModelIdeas.IDEAS` and then use `new BlockCapture("X",this, "static-idea").withPromisedIdea("Y")` as per the "creating frames" page where X is the block to capture a model of and Y is the name you register your idea with.

# Construction

A model idea is constructed with `HashMap<Direction,HashMap<Integer,float[]>> quads` and a list of directions representing approximate faces for lighting. Currently an idea is limited to 6 faces.

The `quads` hashmap does look daunting but is easily broken down, the keys represent thet closest "cube" face to this quads orientation and the internal hashmap represents a 'square' in 3-space where each of the squares corners can be anywhere within a block (where a block's bounds are 0-1,0-1,0-1)
```java
corner = new HashMap<>();
corner.put(0,new float[]{1,1,1});
corner.put(1,new float[]{0,0,1});
corner.put(2,new float[]{1,0,1});
corner.put(3,new float[]{1,1,1});
quads.put(Direction.SOUTH,corner);
```