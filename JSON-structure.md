This page details the JSON that Kinect2JSON outputs.

When no bodies are detected, the JSON looks like this: {"bodies":[]}  
Kinect2JSON only outputs connected bodies.




###Javascript Example:
Initializing a variable

    var jsonObject = null;
Getting the x-coordinate of the head from the first body

    jsonObject.bodies[0].joints[3].x
Getting the id of the second body

    jsonObject.bodies[1].id
Getting the left handstate of the fourth body

    jsonObject.bodies[4].lhandstate