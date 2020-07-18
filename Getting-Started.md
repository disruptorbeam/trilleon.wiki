
# Getting Started

Getting started with this framework can be as simple as downloading the code, dropping it into your assets folder, and adding one line of code to your start-up game logic.

First, you can download the framework by selecting the download button at the top of this website, and then select the source of your download.
The entire framework is available outside of the purview of a dll. You can review it, understand it, and modify it in any way you choose. Drop this framework anywhere under your Assets folder in your Unity project. I recommend the top level "Automation" directory be directly under Assets.
It is important to note that third party dependencies exist in the "Xtra" folder, including TestRails and Pubnub. If you already have this logic in your game code, you may need to remove duplicate dll's and classes. Next, add this code to your game"s start-up script:

**Code**

`//Note: I recommend adding this condition at first just to be safe. As soon as you have a solution to prevent automation from being active on the production environment, remove this and implement that.`
`if(Application.isEditor || Debug.isDebugBuild) {`
`TrilleonAutomation.AutomationMaster.Initialize();`
`}`

This is the minimum needed to get your automation process started! Go ahead and launch the editor. At this juncture, you should not have any compilation errors. It is possible that a very old version of Unity, or a brand new version may display some errors. The framework was previously tested with version 4.x plus. Because of this, errors encountered on older Unity versions should be minimal, and reasonably easy to mitigate. It is currently tested with 5.x + versions of Unity, along with Unity 2017.x on both Mac and PC.

As soon as the new code has compiled into your Unity project, you will notice a new header option on the top tool bar. It is called, "Trilleon". Go ahead and select that option. The selection we want right now is the "Nexus". This is a stylized editor window designed with Single Page Applicationn (SPA)-like web design principles. The vast majority of functionality provided for Trilleon is available through this single editor window with several tabs.

The default home page is the test run page, where all tests, categories, and results can be viewed. Tests can be launched from this page, and meta information on the tests can be viewed easily from here by selecting tests and categories.

Since you do not have any tests yet, you will only see the Example and <Debug> categories listed under the results modules. The <Debug> tests are effectively like Unit Tests, and should not be modified. The framework relies on them to validate proper functionality of the test runner and the logic required to guarantee proper test execution.

Let"s go ahead and validate the framework! press "start" on your Unity editor to launch your game. Then, in the Nexus editor window, search for the caduceus staff button, "☤". This can be found in the button toolbar just above the test status module that shows "Passed", "Failed", "Skipped", etc.
The Nexus will automatically switch tabs to the Auto Console tab, which is where automation logging is stored and displayed. The console will show "Running Trilleon/Validation" in green text at the top. You will soon see logging appear in the console message area. Phase 1 of the validation is very simple and completes very quickly. Phase 1 ALWAYS runs before every new test run is launched. It is simple compilation-based validation that enforces proper framework usage. For example, this checks that all test classes end in the word "Tests".

It also enforces proper usage of the test attributes. For example: If you change the name of a test, and forget to update a reference to it made using the DependencyWeb, you will be notified.

Next, you will notice several logs saying "Launching SomeTest". These debug tests will validate proper test runner execution and test attribute behavior. These tests will take several seconds to complete. Soon, you should see a message saying that phase 2 was successful. Phase 2 ONLY runs when you launch framework validation explicitly. Any time you change code under any folder other than the Game folder, it is strongly recommended that you run the validation to assure that proper test execution is maintained.

**Tip**
You can review the full Auto Console message by double-clicking on the message.
Now, we are ready to get down to the fun stuff, and Write Your First Automation Test!
