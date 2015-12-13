The **Secretary** is a collection of methods located at global scope that handle efficient collision detection and call event listeners when their event triggers. The purpose of the Secretary is to be a central point to track objects and sanely manage event listeners as efficiently as possible.

# Events

One of the Secretary's primary purposes is to provide a clean interface for performing event handling. The following methods are provided to accomplish this task:

- `Secretary.registerEventListener( object, listener, eventType )`
- `Secretary.unregisterAllListeners( object )`

### Secretary.registerEventListener( object, listener, eventType )

Adds a function to the callback table, indexing by event type and by owning object.

- **object**: Table that "owns" the listener function
- **listener**: Function to be called on event trigger. The "object" parameter will
  be passed as the first argument, followed by any other parameters
  that are required for the given event type.
- **eventType**: Type of event the listener is listening for.

### Secretary.unregisterAllListeners( object )

Deletes all callbacks associated with the given object.

- **object**: The object to delete all registered callbacks for.

# Collisions

Collision detection can be expensive and time consuming. The Secretary attempts to optimize this process
by making use of a quad tree data structure for efficient collision detection. The Secretary additionally
provides methods for adding objects, removing objects, updating objects, and retrieving all objects that
intersect a given bounding box.

The Secretary only accepts objects that extend PhysObject, as PhysObject provides methods necessary for
efficiently detecting collisions and retrieving bounding boxes.

- `Secretary.registerPhysObject( object )`
- `Secretary.unregisterPhysObject( object )`
- `Secretary.updateObject( object )`
- `Secretary.getCollisions( top, right, bottom, left )`

### Secretary.registerPhysObject( object )

Registers a new PhysObject with the Secretary.

- **object**: The new object to track collisions with. Must be instance of PhysObject.

### Secretary.unregisterPhysObject( object )

Unregisters a PhysObject with the Secretary, removing them from collision checks
and data structures.

- **object**: The object to unregister. Must be an instance of PhysObject.

### Secretary.updateObject( object )

Updates an object's status in the quadtree and other lists, updating caches
and indexes for fast access. Should only be called for objects that have been
previously registered with the Secretary using `Secretary.registerPhysObject( object )`.

- **object**: The object to update information for.

### Secretary.getCollisions( top, right, bottom, left )

Gets a list of all registered objets whose bouding boxes intersect with the supplied
bounds.

- **top**: Top coordinate of the bounding box to check.
- **right**: Right coordinate of the bounding box to check.
- **bottom**: Bottom coordinate of the bounding box to check.
- **left**: Left coordinate of the bounding box to check.

**Returns**: Table containing indexed array of objects whose bounding boxes intersect
with the supplied coordinates.

# Removal

It is important to remove all references to objects from the game when it is time to destroy
them. The Secretary provides a single, cohesive method for erasing all internal references to
an object, including all callbacks and all collision references.

### Secretary.remove( object )

A convenience wrapper for `Secretary.unregisterPhysObject( object )` and `Secretary.unregisterAllListeners( object )`.