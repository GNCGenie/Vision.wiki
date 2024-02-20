The localisation of points in 3D space is split into two sub problems.

We calibrate the intrinsic parameters of cameras before beginning the localisation.
After which we may fix the cameras anywhere in the room and begin the procedure for obtaining 3D position of points.

First, we use a predefined and known pattern (a checkerboard patter in our case) to calibrate cameras, this method returns the extrinsic parameters of all the cameras by minimising the re-projection error.

> The position where the predefined target is kept is set as the origin of the camera system.

This involves first estimating a rough guess of position of the cameras, this is followed by multiple iterations of bundle adjustment with updated measurements of detected points, to minimise random noise by passing them through a exponential average.

These extrinsic parameters are then fixed and we begin the detection of any feature being localised (in our case aruco markers).
We initialise the 3D location of points via triangulation and then do bundle optimisation on this guess to minimise reprojection errors between all the cameras.

Flow chart for getting extrinsic parameters for the cameras.

![image](https://github.com/GNCGenie/Vision/assets/145656019/61a5f2a2-5314-4192-bc3e-4060373fc67c)

Flow chart for 3D point localisation.

![image](https://github.com/GNCGenie/Vision/assets/145656019/780f14b6-957c-4951-b693-4506ebdce783)
