# References
* [Road Runner Presentation created by Lindsay/Joey](https://docs.google.com/presentation/d/1ar9esKeZ3zk75SZs394Cl14UuSG3b6BPVDt_IoHGNZ4/edit#slide=id.g2414f5e69ba_0_6)
* [RoadRunner Quickstart Repo master branch code (RR version 1.x)](https://github.com/acmerobotics/road-runner-quickstart/tree/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode)
* [RoadRunner Quickstart Repo quickstart1 branch code (RR version 0.5ish)](https://github.com/acmerobotics/road-runner-quickstart/tree/quickstart1/TeamCode/src/main/java/org/firstinspires/ftc/teamcode)
* [Road Runner Tuning Guide](https://acme-robotics.gitbook.io/road-runner/quickstart/tuning)
* [GitHub FtcRobotController repo, master-25-rr-codaRRtesting branch with modifications for RR version 0.5 tuning testing](https://github.com/RobotGirls/FtcRobotController/tree/master-25-rr-codaRRtesting/RoadRunner/src/main/java/com/acmerobotics/roadrunner/drive)
* [FTC-Team-25 repo, issue-95-RRtest branch with auto (strafe, straight, serpentine) and teleop (localization) for RR 0.5ish](https://github.com/RobotGirls/FTC-Team-25/tree/issue-95-RRtest/2024/opmodes)
* [RoadRunner Documentation](https://rr.brott.dev/docs/v1-0/installation/)




# RoadRunner Notes
* Poses - orientation and locaiton on field x,y and yaw of robot. from the field's perspective . can set 0.0 to be center of field or where robot starts off. field is x,y grid
* trajectory - will start at some pose x1,y1,yaw1 and end up at x2,y2,yaw2. and say how to get there. straight line, serpentine ('s'), 
* DeadReckonPath ~ Trajectory
* Segment ~ movement
* FourWheelDirectDriveTrain ~ SampleTankDrive
* task & path method ~ followTrajectory. (joey says followTrajectory is what will be in timeslice).


# Minimum to make an opmode
* DriveConstants file
* Drivetrain file that roadrunner understands
* opmode that builds a trajectory and follows it.
* RR SDK goes from 0.5.6 to 1.0-beta. 

