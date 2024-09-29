# Assume we have already integrated RoadRunner into team-number-FtcRobotController
* [Useful Mentor Info (includes integrating RoadRunner into team-number-FtcRobotController](https://github.com/RobotGirls/FTC-Team-25/wiki/Useful-Mentor-Info)

# Update Orientation of Control Hub on Robot
* [Specify the physical orientation of the Hub on the robot](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html?highlight=imu#physical-hub-mounting)
* If we are are using a mecanum drive train, we can update the control hub physical orientation on the hub in the following file:  ~/Desktop/FIRST/25-FtcRobotController/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/MecanumDrive.java
  * In MecanumDrive.java, search for TODO and change the following UsbFacingDirection to BACKWARD if the usb ports are facing the back of the Robot
    * public RevHubOrientationOnRobot.UsbFacingDirection usbFacingDirection =
                RevHubOrientationOnRobot.UsbFacingDirection.FORWARD;
    * In MecanumDrive.java you can also look at line 248
      * Reference: [Road Runner V1 Tuning - see Drive Classes section](https://rr.brott.dev/docs/v1-0/tuning)
      *         localizer = new DriveLocalizer(); (CINDY: try with this first)
      * Since we are using 2 DEAD WHEELS, we should change it to 
      *         localizer = new TwoDeadWheelLocalizer(hardwareMap, lazyImu.get(), PARAMS.inPerTick)
      * The code expects the parallel, forward-pointing encoder to be named "par" and the perpendicular one to be named "perp".
      * If you choose to use dead wheels, drive encoders are not needed, and those encoder ports can be used for dead wheel encoders. You can change the names in TwoDeadWheelLocalizer/ThreeDeadWheelLocalizer to reflect the motor names of the slots the encoders were connected to.
      * Note that, for [technical reasons](https://blog.eeshwark.com/robotblog/rev-hub-quadrature), ports 0 and 3 on REV hubs are more accurate at high speeds and should be used for the parallel dead wheels.


# Update right side of DRIVE_CLASS below if your drive train is not a mechanum drive train (e.g., if it is a TankDrive.class
  * ~/Desktop/FIRST/25-FtcRobotController/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/tuning/TuningOpModes/MecanumDrive.java
  * public final class TuningOpModes {
    // TODO: change this to TankDrive.class if you're using tank
    public static final Class<?> DRIVE_CLASS = MecanumDrive.class;

# Next connect the robot to the driver station
* Make sure you configure the phone to specify the wheels (frontRight, backRight, fromtLeft, backLeft) and the imu which is on the hub (revhub and/or control hub)
  * MecanumDrive: The class assumes your four wheel motors are named "leftFront", "leftBack", "rightBack", and "rightFront" and your IMU is named "imu" (see NOTE below for motors whose encoder ports are used for deadwheels)
    * Reference: [RoadRunner V1 Tuning - see Drive Classes section](https://rr.brott.dev/docs/v1-0/tuning)
    * IMPORTANT NOTE: According to documentation in Reference above, If you choose to use dead wheels, drive encoders are not needed (i.e., you can unplug the encoder cables from the encoder ports associated with the motors connected to the wheels), and those encoder ports can be used to plug in the dead wheel encoders. You can change the names in TwoDeadWheelLocalizer to reflect the motor names of the slots the encoders were connected to.
       * Two (dead) wheel: Change the right-hand-side of localizer = to new TwoDeadWheelLocalizer(hardwareMap, lazyImu.get(), PARAMS.inPerTick). The code expects the parallel, forward-pointing encoder to be named "par" and the perpendicular one to be named "perp".
       * Note that, for [technical reasons](https://blog.eeshwark.com/robotblog/rev-hub-quadrature), ports 0 and 3 on REV hubs are more accurate at high speeds and should be used for the parallel dead wheels.
       * So, I unplugged the leftFront wheel motor encoder from the drive encoder port 0 and plugged in the encoder cable from the "perp" deadwheel and in the phone configuration, changed the leftFront motor name from "leftFront" to "perp" for the ControlHub port 0, rev ultraplanetary hex motor and also updated the name in the MecanumDrive.java file where the 
         * leftFront = hardwareMap.get(DcMotorEx.class, "perp");
       * I also unplugged the rightBack wheel motor encoder from the drive encoder port 3 and plugged in the encoder cable from the "par" deadwheel and in the phone configuration, changed the rightBack motor name from "rightBack" to "par" for the ControlHub port 3, rev ultraplanetary hex motor and also updated the name in the MecanumDrive.java file
         * rightBack = hardwareMap.get(DcMotorEx.class, "par");

    * Robot configuration of the IMU is automatic, and shouldn’t need changes. But here’s how to confirm or rename your configured IMU.
      * Reference: [Universal IMU Interface - see Configure Imu section](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html?highlight=imu#physical-hub-mounting)
      * In a connected DS app, touch the 3-dots icon at top right, then touch Configure Robot. For any new or existing Configuration, touch Control Hub Portal, then select the Hub with the IMU you want to use. Typically this will be the Control Hub
        * The internal IMU is (always) connected at I2C Bus 0, Port 0. (make sure you name it "imu")
        * The default IMU type shown will reflect the actual unit in this Hub; fix this only if it was incorrectly modified. Your IMU OpModes require a correct choice here.
          * If you don't know which type of IMU is in your control hub, do the following
            * connect your robot to your phone 
            * set your laptop wifi to the robot direct wifi (e.g., TestRig4)
            * then for the phone go to the following URL: 192.168.43.1:8080
               * and go to the manage tab
  
# Next connect adb
  * make sure your laptop is connected to the the direct wifi for your control hub
  * adb connect 192.168.43.1:5555
  * then push play to upload your Tuning opmodes to your robot
    * Reference: [FTC Roadrunner 1.0 Beginner Tutorial](https://www.youtube.com/watch?v=s7j_ja_DWQw)

# Then connect to Dashboard, to help you with your tuning
  * Reference: [Connect to your FTC Dashboard URL](https://rr.brott.dev/docs/v1-0/tuning)
  * make sure your driver station phone is connected to your robot
  * make sure your laptop is connected to the the direct wifi for your control hub
  * in a browser type in the following URL:
    * http://192.168.43.1:8080/dash if are using a phone as your Robot Controller:
    * http://192.168.49.1:8080/dash if you are using the new driver station (NOT the phone!!)

