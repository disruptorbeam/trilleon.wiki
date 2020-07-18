#  Customize And Extend Your Framework 


Trilleon is designed to be a code base that provides all of the test runner logic and tools needed to write automation tests in ANY Unity game. That being said, the driver functionality provided in the basic package is only functionality common to all or most games (SendKeys, Click, Drag, WaitFor, Scroll, etc). Functionality beyond this basic support begins to support specialized game logic, which is intended to be extended by consumers of Trilleon. Because of this, Trilleon is designed to be easy to to extend with your own company or game-specific commands.

As an example; consider a First Person Shooter (FPS). In your game, you may be testing the ability of a character to damage an enemy. Perhaps you want to write a command for your player character to `AimAndShoot()`. You provide the enemy GameObject as an argument, and the player character raises their gun, aims, and fires at the target. Trilleon does not inherently provide this logic. The vast majority of games would have no use for this logic, making it bloat in the code, if this was supplied by the base Trilleon package. Additionally, you may have implemented something very custom to the process of aiming a weapon, or firing it. It makes sense to let you define this sort of driver command. The base driver class is extended in the Game folder by the GameDriver class. Defining this method in that class will instantly make the `AimAndShoot()` method available in all tests by called `Q.driver.`.

I recommend that you review all of the following major points of interest when it comes to extending the Trilleon framework. Each one of these opportunities to extend the framework is either critical to scaling your framework up as the test suites grow - or - at least significant in simplifying the scaling process. Everything that requires, or strongly indicates, an opportunity to extend core functionality is tagged with a "//TODO:" tag before or inside of a wrapper. This is intended to make finding these points of important interest easy. You will also find an explanation of what should be done in its place.

### GameMaster
Your GameMaster class is both a handy "interface" (in the non-technical sense) into AutomationMaster functionality, and a required wrapper for the framework to function. This class has the largest number of wrapper functions that extend core functionality when you add game and company-specific logic to them. Some of the wrappers demarked by "TODO" will be skipped here (such as BasicBuddyInformation()) as they are not necessary for basic code extension, and are explained in more detail in deeper framework analysis.

    **WaitForNoLoadingIndicators()**
    This method is used before every single driver action taken in the Trilleon framework. It is critical to set this if you have a proprietary/custom loading screen and/or loading inidicators. This will tell the framework to always wait for the provided logic/conditions to be met before trying to search for GameObjects. You will DRAMATICALLY decrease the chance of null reference exceptions, and missing GameObjects in test logic by filling this out early in your framework development process. As an example: You may have a loading indicator GameObject that appears in the center of the screen when a request is sent to the server. This indicator GameObject may be named "LoadingIndicator". You could simple add `yield return StartCoroutine(Q.driver.WaitFor(() => !Q.driver.IsActiveVisibleAndInteractable(Q.driver.Find(By.Name, "LoadingIndicator"))));" to this method. That will tell the Test Runner to wait until that LoadingIndicator GameObject is no longer visible to a user, before continuing test execution.

    **WaitForGameLoadingComplete()**
    This method is simpler than the previous one. It is ONLY used in initial Test Runner setup. The logic you provide here will tell the Test Runner to wait for a gameplay situation that can be interacted with by a real user. This would be an intial loading/splash screen sequence. You can use the exact same logic above to tell the framework to wait before beginning the test run.

    **TryDismissErrors()**
    This method will be run after every driver command. If any errors in your system do not guarantee failure of ALL proceeding tests, it behooves you to add logic to dismiss those errors, and try to continue with test execution. Any errors that appear in game execution should be handled in the wrapper, GameAssert.AssertNoErrorPopups()`. Through this method, you can tell the test runner to explicitly fail on an error, or attempt to complete test executiion. If you choose the latter, error popup details are still reported in the test"s results so that any failures can be traced to the encountered error popup(s).

    **PreTestLaunch()**
    This method will run any logic necessary to complete before a test run launches.

    **GlobalSetUpTest()**
    This method will run any logic you want to execute before every test in the framework, unless they explicitly flag the Test Runner to ignore this logic.

    **GlobalSetUpClass()**
    This method will run any logic you want to execute before every class in the framework, unless they explicitly flag the Test Runner to ignore this logic.

    **GlobalTearDownClass()**
    This method will run any logic you want to execute after every class in the framework.

    **GlobalTearDown()**
    This method will run any logic you want to execute before every test in the framework, unless they explicitly flag the Test Runner to ignore this logic.


### Extenders

    **GameDriver**

    Add your own driver functions. Trilleon provides basic Click, ClickAndDrag, WaitFor, and SendKeys functionality. Your game can extend these functions in any way. Simply add your game-specific logic to this file, and it will be accessible anywhere. If your game is an FPS, and you need an "AimAndShoot" function, add it to this class and reference it via `Q.driver.AimAndShoot()`.

    **GameAssert**

    The method, `AssertNoErrorPopups` is where all errors should be detected and handled. If an error encountered should fail the proceeding test, that can be implemented via the provided, commented logic. Further custom assertions should go in this file. For example: Perhaps you have an RTS base building game, and want to do a complex assertion, `AllAiBasesAreActivelyBuildingUnits()`.

    **GameHelpers**

    This class should contain all custom game and company-specific helper functions that can be used by all tests in your framework. These can be as simple and generic as those found in the base helper class, such as `RandomVal()`, or they can be as complex as you need. For example, perhaps you have a feature that plays out the same no matter where it is triggered in the game code. Maybe you have a duel of some type, but the duel itself can be launched from many different scenarios. Each scenario might map directly to a specific PageObject. You might just decide to add the duel logic as a step to one of the PageObjects, and then reference the duel logic from there in every place that you need it. Or, you could add it as a method in this helper function class.


### Wrappers

    **Arbiter**
    The Arbiter is critical to communicating with a server, or anything outside of the client. The Arbiter class provides several wrappers for sending and receiving json data. Additionally, a basic implementation of Pubnub (pubsub service) is provided for you to get you started. All you need to do is create a free Pubnub account, generate keys, and provided the keys in the Arbiter variables corresponding to the keys. After that, you will immediately be able to communicate between a server (such as Jenkins) and the client game application running Trilleon. Alternatively, you may have your own pubsub service, or some socket connection logic that you wish to use. It is easy to replace the actual messaging service used, and just point your service to the rest of the Trilleon logic. Be very careful customizing anything that is not declared as being customizable in this file. Particularly in regards to the parsing of commands received. These commands are used in the server logic pythin scripts, and name changes must be made in several places. Changing logic may cause the Test Runner to behave incorrectly.

    **UnityConsoleBroker**

    The UnityConsoleBroker is a simple wrapper that allows you to point the Trilleon framework directly to your own cheat/command logic. You would enable Trilleon to send commands programmatically and directly to your command logic. There is a native cheat/command console provided by Trilleon (described next).

    **Cheat/Command Console**

    This console can be programmatically interacted with via the UnityConsoleBroker class. Also, you can open the command console gui in-game by pressing tilde ( ` ) on devices with keyboards, or three-finger swipe-up to open on touch devices to open and close. Both your custom console and the native Trilleon console/logic can be used simoultaneously. How to do this is fully explained in the class itself. It is easy and intuitive to extend the list of cheats. You can also use them by game code as a fully-integrated cheat system. What this means is that it does not have to be logic used by Trilleon itself. It can be cheats used by testers, developers, or even game code, if you choose.



### Nexus

    **Generator**

    The generator window contains two sub tabs; the Assistant and Recorder. The Assistant tool displays various automation-relevant details in a manner similar to the Unity Inspector window. When a GameObject is highlighted in the hierarchy window, its details will be presented. The Hierarchy Autoselect option appears here as well. Activating it attaches temporary listeners to all interactable GameObjects in all loaded scenes. When you select the objects, such as a button, in the Game view, it will automatically highlight the object in the hierarchy window, and display its details. If you've ever seen a GameObject in the game, and tried activating/inactivating entires groups of object to narrow down where in the hierarchy window the correct GameObject is stored, then you will adore this feature. The Recorder window allows you to record actions you perform in the game as automation steps. Simply play the game, and the Recorder will log it all. When you are complete, you can modify each step, add assertions, and generate a fully code stub for your new automation test. Simply paste the code into a new test method, and launch the test. In this way, people of any skill level can potentially write automation tests.

    **Settings**

    The Settings window allows you to change and add key value pairs to the config file used by Trilleon. Several values are required values, but all a customizable values. They alter the behavior of Trilleon, where data is stored, and additional options. Any data that your extended code needs can be stored here as well.

    **Additional Tools**

    The Additional Tools window provides a description and link to all windows in the Nexus SWAT tab system. Additionally, functionality will be completed to allow personalization of the display and ordering of windows in the Nexus.

