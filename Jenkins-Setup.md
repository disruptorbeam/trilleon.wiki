# Jenkins Step-by-Step

Feel free to adapt absolutely anything here to suit your needs. The setup provided is how I accomplished this. Other approaches can work just as easily. First, download the Selenium Standalone Server jar file (download) and store it at a location that suits you.
RECOMMENDED - Download the Multiphase job plugin (download) This plugin will allow you to make a master job, such as a master iOS Automation job that launches tests on multiple jobs simoultaneously.

---------------------------------- !THE FOLLOWING CODE GOES ONTO YOUR MULTIPHASE JOB MASTER! ----------------------------------

** Parameterized build options | All of these are string-type parameters **

**RUN_COMMAND >> all**
Command sent to automation framework on client. Can be:
"all" to launch every test
"Example Category" to launch all tests sharing a category name
"*Example_Test_Name" with an asterisk to launch a single test with that matching name

**IGNOREBUDDYSYSTEM >> 1**
Run BuddySystem (multiplayer) tests? 0 is yes, 1 is no.

**PRE_TEST_COMMANDS >> RailsReset5555**
Add any number of CommandConsole commands as string formatted in the following way: Each command is separated by a pipe "|". Inside each command, separate the command name from the arguments using a dollar sign "$". Simply separate multuiple arguments by a space.

**ADDITIONAL_COMMANDS >> {"some_custom_command": true},{"another_custom_command": "Hello, World"}**
List of additional commands that will be supplied in the initial command list to the client. Must be valid json in format {"key_0": 555},{"key_1":"Hello, World!"}.

_Feel free to inject the following as part of a parameterized build, or set them in a shell script._

**DRIVER >> XCUITest**
(Do not edit after setup) - Appium driver to be used for this test run.

**PLATFORM_CAPS >> MAC**
(Do not edit after setup) - Variable used in Selenium Grid registration process. "MAC" for iOS and "ANDROID" for Andriod

**DEVICE_PLATFORM >> ios**
(Do not edit after setup) - The device type being tested on. Either "ios" or "android".

**GAME >> ABC**
(Do not edit after setup) - Acronym / Simple identifier that represents name of game being tested. Ideally 3 characters. Cannot have spaces.

**BASE_SCRIPTS_PATH >> server**
(Do not edit after setup) - Script path where source control pulls contains required scripts.

**HUB_HOST >> 10.13.110.14**
(Do not edit after setup) - The host IP where appium is hosted on the build machine being used to run automation. Can be found by running `java -jar /usr/local/lib/node_modules/selenium-server-standalone/selenium-server-standalone-3.6.0.jar -role hub` and looking at the output.

**HOST >> 127.0.0.1**
(Do not edit after setup) - The appium host.

**APPIUM_LOCATION >> /usr/local/bin/appium**
(Do not edit after setup) - The location where the intended Appium to use is located.

**URL_TO_HTML_REPORT_SCRIPTS >> assets/automation/engine/xtra/resources**
(Do not edit after setup) - Location of TrilleonAutomationReportCss.txt and TrilleonDefaultAutomationReportDataTable.txt will exist in a repository under the child job workspaces.

**COMPANY_JENKINS_BASE_UR L >> https://jenkins.mycompany.com**
(Do not edit after setup) - The base url of this Jenkins server. Used by reports to link to build that generated that report.
Add an Execute Script step to your job.

`#!/bin/bash -l`

`#Clean up any existing processes related to this test run.`
`PID=$(ps aux | grep a[p]pium | awk '{print }')`
`while read -r val; do`
`kill -9 $val`
`done <<< "$PID"`

`PID=$(ps aux | grep p[r]oxy | awk '{print }')`
`while read -r val; do`
`kill -9 $val`
`done <<< "$PID"`

`#Kill old selenium server processes that have been running for over an hour. These are never relevant.`
`PID=$(ps aux | grep s[e]lenium | awk '{print }')`
`while read -r val; do`
`kill -9 $val`
`done <<< "$PID"`

`#Start Selenium Grid hub.`
`nohup java -jar /usr/local/lib/node_modules/selenium-server-standalone/selenium-server-standalone-3.6.0.jar -role hub 2>&1 & #Edit this to match the file location and jar name of your jar download!`

Below the shell Execute Script step above, add a MultiJob Phase step to your job. Simply add a child job, which is the name of the job(s) that run on a specific device. If you do not have this job yet, don't worry, we will describe what needs to be done to make that job below. When that is created, you will want to come back here and enter the job(s) names, 1 by 1, into this MultiJob Phase step.

Next, add Copy Artifacts steps for each of the child jobs, and pull the artifacts up. Make sure to select "Flatten Directories" so that the artifacts are on the base workspace level of this master job. After these artifact copy steps, add another Execute Shell step:

`#!/bin/bash -l`

`#Do some extra cleanup. Even though we run these next 3 commands before launching, its good to run them after to keep things as clean as possible on the build machine.`
`#Clean Up Selenium Grid`
`PID=$(ps aux | grep s[e]lenium | awk '{print }')`
`while read -r val; do`
`kill -9 $val`
`done <<< "$PID"`

`#Clean up any existing processes related to this test run.`
`PID=$(ps aux | grep a[p]pium | awk '{print }')`
`while read -r val; do`
`kill -9 $val`
`done <<< "$PID"`

`PID=$(ps aux | grep p[r]oxy | awk '{print }')`
`while read -r val; do`
`kill -9 $val`
`done <<< "$PID"`

`#IMPORTANT! Modify the following code to match the artifact names etc from your child jobs for this run.`
`TEST_STATUS=$(cat iPhone7_results.txt | awk -F "|" '{print }')`
`BUILD_NUMBER=$(tr ' ' ' ' < iPhone7_results.txt | awk -F "|" '{print }')`
`PASS_FAIL_COUNT=$(cat iPhone7_pass_fail_count.txt)`
`PASS_COUNT=$(grep -o "P" <<<"${PASS_FAIL_COUNT}" | wc -l | tr -d ' ')`
`FAIL_COUNT=$(grep -o "F" <<<"${PASS_FAIL_COUNT}" | wc -l | tr -d ' ')`

`echo "IPHONE7_RESULTS=${TEST_STATUS}" >> results.properties`
`echo "IPHONE7_BUILD_NUMBER=${BUILD_NUMBER}" >> results.properties`
`echo "IPHONE7_PASS_COUNT=${PASS_COUNT}" >> results.properties`
`echo "IPHONE7_FAIL_COUNT=${FAIL_COUNT}" >> results.properties`

`TEST_STATUS=$(cat iPadMini2_results.txt | awk -F "|" '{print }')`
`BUILD_NUMBER=$(tr ' ' ' ' < iPadMini2_results.txt | awk -F "|" '{print }')`
`PASS_FAIL_COUNT=$(cat iPadMini2_pass_fail_count.txt)`
`PASS_COUNT=$(grep -o "P" <<<"${PASS_FAIL_COUNT}" | wc -l | tr -d ' ')`
`FAIL_COUNT=$(grep -o "F" <<<"${PASS_FAIL_COUNT}" | wc -l | tr -d ' ')`

`echo "IPADMINI2_RESULTS=${TEST_STATUS}" >> results.properties`
`echo "IPADMINI2_BUILD_NUMBER=${BUILD_NUMBER}" >> results.properties`
`echo "IPADMINI2_PASS_COUNT=${PASS_COUNT}" >> results.properties`
`echo "IPADMINI2_FAIL_COUNT=${FAIL_COUNT}" >> results.properties`

**Tip**

After this step, you will want to create a step for Inject Variables for the results.properties file. Use the injected variables in your final job steps to report on test run results. Whether you build and send an email, or send alerts to Slack or HipChat.

---------------------------------- !THE FOLLOWING GOES INTO ANY CHILD JOB FOR THE PREVIOUS JOB! ----------------------------------

First, pull down the required code for the steps from your repo. Required code will be the javascript and css files located in assets/automation/engine/xtra/resources, along with the scripts located outside of the asset folder under server/*. Make sure these locations in your workspace match the provided/associated parameters above in the parent (MultiJob).

`#!/bin/bash -l`
`export DEVICE_UDID="ADD_YOUR_DEVICES_UDID_HERE" #Used to differentiate device within Appium and adb. Must match "instrument -s devices" record.`
`export APPIUM_DEVICE="iPhone7" #Example. Set with the name of the device you are using.`
`export PLATFORM_VERSION="11.0.3" #Not critical to be accurate, but helps appium. It's the device's OS version.`
`export UNIQUE_PORT=5090 #Must be unique amongst all jobs that can run on the same build machine.`
`export WDA_LOCAL_PORT=5091 #Must be unique amongst all jobs that can run on the same build machine.`
`export UNIQUE_CALLBACK_PORT=5092 #Must be unique amongst all jobs that can run on the same build machine.`
`export UNIQUE_BOOT_PORT=5093 #Must be unique amongst all jobs that can run on the same build machine.`
`export GRID_IDENTITY_PREFIX="iPhone7iOS11.0.3" #Example. Set this with the identifier that your device declares. Load your app with automation active - then three-finger swip up to open the command console - then type "ad" to get the automation details (this will print data that includes the device identifier).`
`export BUDDY="PLACEHOLDER" #This can remain as placeholder until you are ready to try the buddy system. This is the GRID_IDENTITY_PREFIX of the buddy device to connect with.`
`export BUDDY_RELATIONSHIP="primary" #This is primary or secondary. One device must be primary, and the other must be secondary.`
`export DEFAULT_DIRECTORY=$(pwd) #Current working directory of the Jenkins job.`

`chmod a+rwx ${DEFAULT_DIRECTORY}/${BASE_SCRIPTS_PATH}/sh/RunAppiumLocal.sh #Some source control options, such as Helix, may lock files. Just unlocking to be sure.`
`${DEFAULT_DIRECTORY}/${BASE_SCRIPTS_PATH}/sh/RunAppiumLocal.sh #Run automation.`

Archive: iPhone7.zip, iPhone7_results.txt, iPhone7_pass_fail_count.txt (Replace "iPhone7" with APPIUM_DEVICE name as set above)

Finally, add a Publish JUnit XML Step and grab this file to load: "TEST-all.xml"

Feel free to report on any data you like. For example, we use a Plot Build Data plugin. The following files are generated by the test scripts: gc_usage.properties, fps.properties, game_load.properties These files are the average garbage collection, average FPS, and game load time data. These are then used to report metrics between all job runs. This is different in test reports, which provide these metrics for many samples within the single test run.
