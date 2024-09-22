# [Adding a new ssh key to your github account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

# [How to Copy Road Runner v1.0 into 5218-FtcRobotController or 25-FtcRobotController](https://rr.brott.dev/docs/v1-0/installation/)
* At the beginning of a new season, fork the [FTC's SDK FtcRobotController Repo](https://github.com/FIRST-Tech-Challenge/FtcRobotController) into RobotGirls' 5218-FtcRobotController and 25-FtcRobotController 
* Then git clone \<team-number\>-FtcRobotController into your laptop's ~/Desktop/FIRST directory
* Then go to the [FTC Road Runner Installation Documentation](https://rr.brott.dev/docs/v1-0/installation/) web page
  * Then per the [FTC Road Runner Installation Documentation](https://rr.brott.dev/docs/v1-0/installation/) git clone the RR quickstart repo into your ~/Desktop/FIRST directory
    * cd ~/Desktop/FIRST 
    * git clone https://github.com/acmerobotics/road-runner-quickstart.git
  * Then copy the teamcode files from the road-runner-quickstart directory to the <team-number>-FtcRobotController teamcode directory (NOTE: you can either do this directly into the FtcRobotController 'master' branch or create a git issue for the road runner integration into FtcRobotController and put the changes into the git issue branch of \<team-number\>-FtcRobotController.
    * cd ~/Desktop/FIRST/road-runner-quickstart/TeamCode/src/main/java/org/firstinspires/ftc/teamcode
    * cp -pR * ~/Desktop/FIRST/\<team-number\>-FtcRobotController/TeamCode/src/main/java/org/firstinspires/ftc/teamcode
* Then bring up Android Studio and "open" and provide the path to your \<team-number\>-FtcRobotController directory (which is likely in ~/Desktop/FIRST/\<team-number\>-FtcRobotController)
* Next update the TeamCode build.gradle file following the instructions in [FTC Road Runner Installation Documentation](https://rr.brott.dev/docs/v1-0/installation/) 
