# [Adding a new ssh key to your github account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
* [Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* [How to migrate from HTTPS to SSH github](https://stackoverflow.com/questions/57230972/how-to-migrate-from-https-to-ssh-github)

# [How to Copy Road Runner v1.0 into 5218-FtcRobotController or 25-FtcRobotController](https://rr.brott.dev/docs/v1-0/installation/)
* At the beginning of a new season, fork the [FTC's SDK FtcRobotController Repo](https://github.com/FIRST-Tech-Challenge/FtcRobotController) into RobotGirls' 5218-FtcRobotController and 25-FtcRobotController 
* Then git clone \<team-number\>-FtcRobotController into your laptop's ~/Desktop/FIRST directory
* Then go to the [FTC Road Runner Installation Documentation](https://rr.brott.dev/docs/v1-0/installation/) web page
  * Then per the [FTC Road Runner Installation Documentation](https://rr.brott.dev/docs/v1-0/installation/) git clone the RR quickstart repo into your ~/Desktop/FIRST directory
    * cd ~/Desktop/FIRST 
    * git clone https://github.com/acmerobotics/road-runner-quickstart.git
  * Then copy the teamcode files from the road-runner-quickstart directory to the <team-number>-FtcRobotController teamcode directory (NOTE: you can either do this directly into the FtcRobotController 'master' branch or create a git issue for the road runner integration into FtcRobotController and put the changes into the git issue branch of \<team-number\>-FtcRobotController. If you use the git issue branch, don't forget to merge it back to the 'master' branch once you are satisfied that you have properly integrated the Road Runner teamcode files into \<team-number\>-FtcRobotController
    * cd ~/Desktop/FIRST/road-runner-quickstart/TeamCode/src/main/java/org/firstinspires/ftc/teamcode
    * cp -pR * ~/Desktop/FIRST/\<team-number\>-FtcRobotController/TeamCode/src/main/java/org/firstinspires/ftc/teamcode
* Then bring up Android Studio and "open" and provide the path to your \<team-number\>-FtcRobotController directory (which is likely in ~/Desktop/FIRST/\<team-number\>-FtcRobotController)
* Next update the TeamCode build.gradle file following the instructions in [FTC Road Runner Installation Documentation](https://rr.brott.dev/docs/v1-0/installation/) 
* Then in Android Studio, run gradle sync and ensure that its builds successfully.

# Perform Tuning for your Robot per the [Road Runner Tuning Guide](https://rr.brott.dev/docs/v1-0/tuning/)
* Read the directions in the [Road Runner Tuning Guide](https://rr.brott.dev/docs/v1-0/tuning/)
## Set the logo and USB direction of your IMU using the instructions on the [](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html?highlight=imu#physical-hub-mounting).
* According to the [FTC Universal IMU documentation](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html) 
  * In September 2022, REV Robotics began shipping [Control Hubs](https://www.revrobotics.com/rev-31-1595/) with a different internal Inertial Measurement Unit (IMU). The new IMU chip is designated [BHI260AP](https://www.bosch-sensortec.com/products/smart-sensor-systems/bhi260ap/), replacing the existing Hub’s IMU chip [BNO055](https://www.bosch-sensortec.com/products/smart-sensors/bno055/)
  * The [Software SDK](https://github.com/FIRST-Tech-Challenge/FtcRobotController/releases) version 8.1 introduced a universal interface that supports both the BHI260AP and BNO055 IMU. This basic tutorial introduces some new features:
    * robot configuration allows selection of IMU type
    * universal classes and methods supporting both IMU types
    * three ways to specify Hub mounting orientation on the robot
  * Teams wanting to use the newer IMU are required to:
    * use SDK 8.1 or newer 
      * IMPORTANT: the FTC SDK that was copied over to RobotGirls on 9/21/2024 is Version 10.1 (20240919-122750)
    * update the Control Hub OS to 1.1.3 or newer.
      * instructions on how to determine the Control Hub version can be found at [FTC Universal IMU Interface Documentation](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html)
