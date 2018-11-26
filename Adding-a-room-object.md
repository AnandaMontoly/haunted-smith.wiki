Rooms are complicated because they are both objects and entries within the location dictionary.
However, adding one is perfectly manageable as long as you remember all the steps.
1. Initialize the room object. Do this in a lower point in the code from the commands which will be present within the code.
2. If we're adding the room location "kitchen", we would want to do kitchen= Room(all of the arguments here)
3. The arguments for the room are its name(this should have no spaces and camel caps)
4. it's printed name - this is what shows up in the actual program.
5. it's description - this is what shows up as information about the room that the user is in.
6. a list(important) of lists.  The inner lists will be the name of commands and whether or not they are shown within(this being a boolean True or False).  Commands will have to be made as objects higher up in the code.
7. add the room object to the locations dictionary as "name"(this being the no space/camel caps one):roomName(this being the object).
