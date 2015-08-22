This page details the JSON that Kinect2JSON outputs.

The highest level is the "bodies" array. It contains the up to six bodies the Kinect v2 can track in indexes 0-5.

When no bodies are detected, the JSON looks like this: {"bodies":[]}  
Kinect2JSON only outputs tracked bodies.

Each body has four values, an "id" object, an "lhandstate" object, and an "rhandstate" object, and a "joints" array.

The "id" object is the id of the body assigned to it [by the kinect](https://msdn.microsoft.com/en-us/library/windowspreview.kinect.body.trackingid.aspx).

The "lhandstate" and "rhandstate" objects are numbers representing the [handstates of the body from 0-4](https://msdn.microsoft.com/en-us/library/windowspreview.kinect.handstate.aspx). Note: The Kinect v1 does not support handstates.

The "joints" array contains the [26 joints the kinect tracks](https://msdn.microsoft.com/en-us/library/microsoft.kinect.jointtype.aspx). Note: The Kinect v1 does not support the "Shoulder Center", both Hand Tips, and both Thumb joints.

Each joint has four values, a "name" object, "x", "y", and "z" objects.

The "name" object is the [name of the joint](https://msdn.microsoft.com/en-us/library/microsoft.kinect.jointtype.aspx).

The "x", "y", "z" objects are the coordinates of the object in meters from the kinect depth camera similar to [a camera space point](https://msdn.microsoft.com/en-us/library/windowspreview.kinect.cameraspacepoint.aspx).

###Javascript Example:
Initializing a variable

    var jsonObject = null;
Getting the x-coordinate of the head from the first body

    jsonObject.bodies[0].joints[3].x
Getting the id of the second body

    jsonObject.bodies[1].id
Getting the left handstate of the fifth body

    jsonObject.bodies[4].lhandstate