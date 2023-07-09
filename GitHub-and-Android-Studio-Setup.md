# How to create a GitHub account
1. Go to https://github.com and click "Sign up"
1. Enter your email address. It's recommended to use your <name>@rocknrollrobots25.com email, but if you prefer to use another email address, just remember which one. You'll need to access this email to receive your account activation link, so pick one you can log into!)
1. Create a password
1. Read the GitHub Terms of Usage and Privacy Policy. Talk to your parents if you don't understand or have any questions
1. Choose the personal plan: "Unlimited public repositories for free"
   - You do NOT need to click on the "Help me set up an organization next"
   - Answer the "How would you describe your level of programming experience?" question
   - Answer the "What do you plan to use GitHub for?" and select "Other" (you can select the other boxes also if they apply)
   - Answer the "Which is closest to how you would describe yourself" with "I'm a student"
1. GitHub will send you an activation email to the email you supplied earlier with a link to activate the account. Click the URL link in the email that you receive

Congratulations! You have successfully created your GitHub account.

# Set up environment (copying .bashrc and .bash_profile)
Not sure what command line is? See [Intro to Command Line Interface](https://github.com/RobotGirls/FTC-Team-25/wiki/Intro-to-Command-Line-Interface)
### What are .bashrc and .bash_profile?
- Both .bashrc and .bash_profile set up and customize your command line environment. This is where you can put keyboard shortcuts or path variables
  - .bashrc is run when you start a new bash instance, like when you type /bin/bash in a terminal (non-login shell)
    - This file contains things that you need in every shell you open, like aliases, functions, etc. These 'per shell' session items are not inherited from the environment
  - .bash_profile is executed to when you login (ex. type username and password) via console, either physically at the machine or through SSH (login shell)
    - This file contains things that only need to be defined once at login time, like PATH, environment variables, startup programs, etc.
    - In most cases, you also need the things from .bashrc in your login shell. That's why .bash_profile sources .bashrc, but .bashrc doesn't usually source .bash_profile
- On OS X, Terminal by default runs a login shell every time. This is a little different than most other systems, but you can configure that in preferences

### How to set up .bashrc and .bashrc_profile
1. Open a terminal window and make a FIRST directory by typing the following:
   - mkdir ~/Desktop/FIRST
1. Change directory (cd) to the FIRST directory
   - cd ~/Desktop/FIRST
1. Clone the java-rnrr/software repository
   - git clone https://github.com/java-rnrr/software.git
   - If you get the following message: "xcode-select: note: no developer tools were found at '/Applications/Xcode.app', requesting install", then either install xcode or download a newer version of GIT.
     - In System Preferences, click Security & Privacy, then click General. Click the lock and enter your password to make changes. Select App Store under the header “Allow apps downloaded from.” and select "App store and identified developers" 3 ways to install from unidentified developers on macOs sierra
1. Change directory into 'software' directory
   - cd ~/Desktop/FIRST/software
1. Copy bashrc and bash_profile into your home directory
   - cp bashrc ~/.bashrc
   - cp bash_profile ~/.bash_profile
1. Determine your user name
   - echo $USER
1. Edit the ~/.bashrc file by opening the editor vi
   - vi ~/.bashrc
1. Remove the '#' at the beginning of the 'export' line and replace REPLACE_WITH_YOUR_USER_NAME with your user name

# How to set up your GitHub SSH keys
Follow GitHub's instructions on [how to add a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

# How to download (clone) team repositories from GitHub (FTC, terkel, FTC-Team-25/FTC-Team-5218)
1. Go to https://github.com/RobotGirls
1. Click on the FtcRobotController repo
1. Click on the green "Code" button to open the pulldown menu. Under "Clone", click "SSH". Click on the overlapping double squares to copy the git repo name git@github.com:RobotGirls/FtcRobotController.git
1. Open a terminal window on your PC or Mac and change directory (cd) to the FIRST directory
   - cd ~/Desktop/FIRST
1. Clone the FtcRobotController repository
   - git clone git@github.com:RobotGirls/FtcRobotController.git
1. Repeat the same steps for the terkel repo
   - git clone git@github.com:RobotGirls/terkel.git
1. Repeat the same steps for the FTC-Team-25 or FTC-Team-5218 git repo, depending on which team you belong to.
   - git clone git@github.com:RobotGirls/FTC-Team-25.git
   - git clone git@github.com:RobotGirls/FTC-Team-5218.git
1. Change directory into the FtcRobotController repo
   - cd FtcRobotController
1. Depending on your team assignment, check out your team's road runner branch
   - git checkout master-25-rr
   - git checkout master-5218-rr

# How to install and configure tkdiff
TODO

# How to install JDK and Android Studio
1. Check the list of system requirements on the [Android developer’s website](https://developer.android.com/studio/install) to verify that your system satisfies the list of minimum requirements 
1. [Android Studio Download](https://developer.android.com/studio)
   - Click the "Download" button. Click the "I have read terms and conditions..." option and click the "Download" button
   - Click on the downloaded file and drag it to applications

- The Android Studio Tutorial in the link below shows you how to download Android Studio in Section 8
  - [FTC Android Studio Programming Training Manual](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/android-studio-guide.pdf)
- Alternatively, watch the following video and follow the additional instructions listed below:
  - [FTC Tutorials: Android Studio Setup and Installation](https://www.youtube.com/watch?v=uTjYo9w0TaY&ab_channel=SwerveRobotics)
    - If the tutorial is moving too fast, turn on closed-captioning (CC) and use the settings to slow the speed to 0.75 or even 0.5
  
## How to update Android Studios
- Open Android Studios
- Click on Configure->Check for Updates
- Update and Restart

# How to install Java SDK and SRE
TODO
- If PC update path, c:'Program Files'