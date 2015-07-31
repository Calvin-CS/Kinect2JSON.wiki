This page details the JSON that Kinect2JSON outputs.

The highest level is the "bodies" array. It contains the up to six bodies the Kinect v2 can track in indexes 0-5.

When no bodies are detected, the JSON looks like this: {"bodies":[]}  
Kinect2JSON only outputs tracked bodies.

Each body has four values, an "id" object, a "joints" array, an "lhandstate" object, and an "rhandstate" object.

"id" is the id of the body assigned to it [by the kinect](https://msdn.microsoft.com/en-us/library/windowspreview.kinect.body.trackingid.aspx).

###Javascript Example:
Initializing a variable

    var jsonObject = null;
Getting the x-coordinate of the head from the first body

    jsonObject.bodies[0].joints[3].x
Getting the id of the second body

    jsonObject.bodies[1].id
Getting the left handstate of the fourth body

    jsonObject.bodies[4].lhandstate