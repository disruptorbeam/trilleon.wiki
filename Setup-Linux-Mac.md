# Setup Linux/Mac Appium

This page gives you a step by step explanation for all dependencies your build machine needs to run Trilleon on a Jenkins server. This explanation is for Shell scripts in a Linux/Mac command line terminal. Trilleon uses Appium and Selenium Grid to set up X number of concurrent automation runs on the same machine at the same time. Appium is only used to load the app onto device, launch it, and accept device level alerts. Trilleon does the rest on the client side. This tutorial assumes your server is a MacOS which is a good idea to use if you require automation of iOS devices. This tutorial uses Xcode heavily, to that end. If you are only automating WebGL, Android etc, then there are only very minor differences when setting up for Linux. (Adding Android-specific steps next) If those discrepencies are not at least mentioned, please let me know so I can update this tutorial.

**Tip**

I strongly recommend you use a dedicated build machine for automation. It may not ever be a problem, but dependencies you require in other, unrelated build processes can very easily contaminate or clash with the dependencies used by Appium. Appium is very fragile at this juncture, and removing as many possibly points of failure as you can is a smart approach. Of course if you are using physical machines, and can't just spin up a new VM, it's understandable that you can't instantly grab a new device. Just keep in mind that problems can potentially occur down the road. Problems that may make you curl up in the fetal position. Also, if you just want to test that this process works on your own day-to-day work machine, that is a smart first step. Once you get it working there, you can replicate this procedure on your build machine.
The first step is to download HomeBrew, a package manager for MacOS. Alternatively, you would download LinuxBrew for Linux(a fork of HomeBrew). While you're at it, install npm, once "brew" is done.

### Code

`/usr/bin/ruby -e "$(curl -fsSL https://raw. githubusercontent. com/Homebrew/install/master/install)"`
`brew install npm`

The next step is to download Appium and its direct dependencies.

**Tip**

Note the "-g" flag. This will store the dependencies in /usr/local/lib/node_modules. You can instantly access this path by opening a Finder window, pressing cmd+shift+g, and pasting the path (then press enter). Be careful that you do not accidentally install some dependencies without "-g", and some with. When you ommit this flag, the dependencies are stored in ~/Library/node_modules. I have run into situations where I expected a symlink to /usr. . . , and was debugging issues against the files in that location, but my system was actually using ~/Library. . . files. A sharp user may never have this problem, but it is potentially an easy mistake to make. Not to mention that storing these dependencies in ~/Library makes them inaccessable to other accounts on the same machine.

### Code

`#These are universal dependencies`
`npm install -g appium`
`npm install -g carthage`

`# This is needed to allow Appium to run drivers on multiple devices simoultaneously.`
`npm install -g selenium-grid`

`# The following are required by IOS automation drivers, although ideviceinstaller and libimobiledevice are used for older devices.`
`npm install -g ios-deploy`
`brew install ideviceinstaller`
`brew install libimobiledevice --HEAD`
`sudo gem install xcpretty #Used to prettify Xcode output`

`#This is a handy tool to make sure you have met the bare minimum (and probably all) the requirements to get Appium running.`
`npm install -g appium-doctor`
`Now we can install a few more peripheral dependencies. Note that Pubnub is not mission-critical. If you already have a replacement solution, you are welcome to set that up instead. The default implementation, however, uses Pubnub as the means of communicating between a server and device.`
`Code`
`#Python will get us Pubnub, and the Python Appium client, which will allow us to run our code in py scripts.`
`brew install python3`
`sudo chown -R ~/Library/Python/3.X #Replace "X" with your most current version of Python. Prevents possible error where this directory is locked, which prevents proper installation.`
`pip3 install Appium-Python-Client`

`# This pubnub version is required with the given syntax in the supplied py scripts. Feel free to use an updated version, but you may need to update the syntax in the py scripts too.`
`sudo easy_install pip`
`pip3 install pubnub>=4.1.0";`

We are on the homestretch, and on to the final download. You will need to download an updated version of Java here: http://www. oracle. com/technetwork/java/javase/downloads/. At the time of this posting, Java 1. 9 is not supported by Jenkins, so I recommend downloading a version of Java 1. 8x. If you have not manually update Java on your machine, you are likely at a version such as 1. 6. X. Once you have downloaded this dependency, you can place the folder (which sould be something like jdk-8. 152. jdk) at this exact path: (Go to finder and press cmd+shift+g) /Library/Java/JavaVirtualMachines/. 

Finally there's a few updates we need to make to our system.

### Code

`#Download xmlrunner`
`pip3 install unittest-xml-reporting`

`#Update the following variable to exactly match the path of the item you just added in the above comment.`
`#Please notice that the "X" characters in 1. X. X. jdk should exactly match the name of the folder you just copied. "X" is just a placeholder.`
`export JAVA_HOME =/ Library / Java / JavaVirtualMachines / 1. X. X. jdk / Contents / Home`

`# Make sure our Java version matches the version of the library we just added. If not, try restarting the machine, and try again.`
`java --version`

`# If our last command checks out, it's time to update our $PATH variable with our $JAVA_HOME path.`
`export PATH=$JAVA_HOME/bin:$PATH`

`# Now, this is a direct XCUITEST driver dependency. XCUITEST is an iOS driver, and if you are not automation for that platform, this can be ignored.`
`# NOTE! This assumes the following path is the correct path to your appium-xcuitest-driver library. If it is not, update the path as needed.`
`mkdir -p /usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/Resources/WebDriverAgent.bundle`
`/usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/Scripts/bootstrap. sh -d`

`# Now run this to check that our IOS Appium services meet the minimum requirements. At this point, you should see gree checks next to all IOS related parameters.`
`appium-doctor`

Android is much easier. To setup Android, run the following commands. Go to https://developer.android.com/studio/index.html and download the current Android toolset. After installation, make sure that your "adb" toolset is installed properly. Run "adb -devices" and make sure that the bash console can find adb. If adb cannot be found, or any other errors occur later in the process, make sure the following is set in your .bash_profile file (located in your username directory on the same level as the hidden Library folder. Create this file if it does not already exist).

**Code**

`#These should match up with the default install directories, but if you encounter any problems, make sure these match with where your sdk is installed.`
`export ANDROID_HOME=$HOME/Library/Android/sdk`
`export PATH=$PATH:$ANDROID_HOME`
`export PATH=$PATH:$ANDROID_HOME/tools`
`export PATH=$PATH:$ANDROID_HOME/build-tools`
`export PATH=$PATH:$ANDROID_HOME/platform-tools`

Next, let's install the socket communication requirements. This is an alternative way to communicate between your CI server and client devices at test.

### Code

`brew install redis`
`ln -sfv /usr/local/opt/redis/*.plist ~/Library/LaunchAgents`
`launchctl load ~/Library/LaunchAgents/homebrew.mxcl.redis.plist`
`sudo -H pip3 install redis`

Next, you may want to add logic that will start this redis server whenever the server machine re/starts. There are multiple ways to launch daemons on start of the machine. Search online and choose the method that is right for you. The following code in a bash script will launch the redis server.

### Code

`redis-server /usr/local/etc/redis.conf --port 9595 #This port must match the port that you provide both in BaseAppiumTest.py and TrilleonConfig.txt!`

**Tip**

Be careful how you launch the redis server. If more than one server instance is running at once, even if they are on different ports, you may find that the pubsub system does not appear to receive messages from the client devices.
This part is critical to proper SocketConnectionStrategy functionality. Go to the redis.config file on your automation build slave/master, typically located at /usr/local/etc/redis.config. Find the following lines and edit them as follows.

### Code

`#Find this line`
`bind 127.0.0.1 ::1`
`#And comment that line out so that it shows`
`#bind 127.0.0.1 ::1`

`#That will allow it to bind to the IP address of the build machine, so that your devices can connect to redis on that address.`

`#Next find this`
`protected-mode yes`
`#And set it to`
`protected-mode no`

`#That will allow your devices to find the IP address on your local internet/within your VPN.`

At this juncture, I want to mention that my approach to this setup is not necessarily the best approach, and if you think you know a better way to handle this, I encourage you to explore it and notify me so that I can update documentation. The next step is to tether your devices to your Mac slave/master's internet. I accomplished this by disabling wifi on the devices, and enabling internet sharing on the Mac (through Preferences > Sharing > Internet Sharing). With the internet shared to attached iPhone devices and iPad devices, the iOS devices were ready to properly find and connect to this simple redis server and run automation against the SocketConnectionStrategy. For Android devices, I downloaded the horndis driver to allow Android tethering to Macs. With that in place, Android devices could share internet with the Mac build machine, allowing access to the local redis server.

Now for the fun stuff (and by that I mean the tragic and sometimes frustrating stuff) for IOS. We need to open Xcode. If you do not have this developer tool, download it now from the App Store. With Xcode open, you should open /usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/WebDriverAgent. xcodeproj. In the left-most "heirarchy" window, select the top level WebDriverAgent parent. In the info pane displaeyed in the center of the app, select the header option that displays both up and down arrows (denoting a dropdown). In this dropdown, select WebDriverAgenLib/. Look for the category, "Signing". Under this category, select "Automatically manage signing". Select your team from the drop down. If you have not downloaded the certificate from your Apple Developer account, make sure you do so, and restart Xcode. The cert must be IDENTICAL to the one used to sign the actual app that you are testing. This will allow the WebDriverAgent app to interact directly with your app.

If any error appears selecting your "Team" for "Signing", change the name of your Identity > Bundle Identifier to anything else. When you return, deselect and reselect your Team and the error should disappear.

Return to the dropdown at the top left of the info pane, and now select "WebDriverAgentRunner". Repeat this process. And you are now ready to graduate to the actual Jenkins build setup tutorial.

**Tip**

You may want to restart your machine at this point, just to be safe.
Next, setup your CI build. You can find the instructions here (Guide for Jenkins. Adapt as needed for other CI servers).
