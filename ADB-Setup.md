# Setup for Remote Communication between PC and Rover Control (RC) Phone
## Setup ADB
   * Plug in Android phone to laptop with USB cable
   * You may have to source ~/.bashrc assuming you've put the path to adb in your .bashrc file 
   * adb devices    // shows which devices are attached
   * Make sure your PC is on the same wifi as the phone (e.g., "MSS Student" or "MSS Staff") Do NOT use the DIRECT-xxx wifi connections!!
   * On the phone, under wifi select wifi name (e.g., "MSS Student" or "MSS Staff") and click on connected wifi and look for IP address (e.g., 10.40.0.37 for MSS Student)  Actually under wifi, click on the gear icon for settings 
   * adb devices    // shows which devices are attached
     * NOTE: if you do not see the phone device, then try the following 
       * "adb kill-server" then 
       * "adb start-server"  
   * adb usb   # make sure adb is in usb mode
   * adb tcpip 5555
   * Do an adb connect. For example:
     * adb connect 10.0.1.198   
       * To find this ip address, go on your robot controller phone settings->about->status->ip address
   * Now you can disconnect the USB cable 
   * You may want to open the adb window at the bottom of Android Studio in order to see the robot log output
## TROUBLESHOOTING: 
   * If you are having trouble with the connection, try "adb disconnect" and redo the adb commands above 
   * Note that if another computer was previously connected to the same IP (10.0.xxx.xxx) that can be found under settings->wifi->gearSettings, then they must do a 'adb disconnect 10.0.xxx.xxx' or just an 'adb disconnect' which disconnects all devices
   * Note there was a case where the 'adb connect 10.0.xx.xxx' was successful, when the phone was connected, but once it was disconnected, then it couldn't find the connection, so first we checked 'adb devices' (while the phone was disconnected) and it found the device, then re-did the 'adb connect 10.0.xx.xxx' and it worked.