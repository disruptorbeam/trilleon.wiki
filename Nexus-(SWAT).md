# Explore The Nexus

## Explore The Nexus

Video demo: https://www.youtube.com/watch?v=jAHFmVnG1Kk

The Nexus is a hub where almost all Trilleon support content can be accessed and modified. It is designed as a Single Page Application (SPA). What this means is that many editor windows are instantly accessable from this hub. There is no need to work with multiple open windows at once. Loading of content is instantaneous. The design is simple and intuitive. Custom tooltips, enhances gui elements, and extended editor functionality are designed to make using Unity Editor div a better experience than the native functionality can provide.
The Nexus can be accessed by shortcut using "option + shift + A". Alternatively, select the header dropdown titled, "Trilleon". Then select the Nexus option.

## Nexus Editor Windows

    ### Tests View ⇊

    Displays all tests in the framework, organized by Category and Subcategory. Alternatively, one can view all tests in a flat format that alphabetically lists only the test"s names. Launch tests in various ways, with a high degree of control over partial test run launches.

    ### Auto Console✦

    Displays all incoming framework logging. Most logging in Trilleon is presented to users from this location. The intent is to prevent a large amount of logging to dilute the Unity logging, which already tends to be crowded in most games. Log details can be examined in more detail by double-clicking the log entry. Selecting a passed or failed tests will trigger a single-test html report to be opened in your default browser.

    ### Test Results☑

    All previous test run reports are accessible from this tab, along with pass/fail count and time of run. You can open the report or delete it from this location.

    ### Generator●

    The generator contains two sub-tabs. The Assistant provides a set of detailed, automation-relevant meta data on any object that you select in the hierarchy window. With the "Hierarchy Autoselect" feature, Trilleon will automatically select a gameobject in the hierarchy window when you interact with it in the Game itself. When an object is selected, you can choose various ways to interact with it, before generating a code stub that can be copy-pasted into your test code. The other tab is the Recorder. In this tab, you can begin recording your actions. Listeners will be attached to interactable objects in your game, and steps will be recorded as you play the game out manually. When finished, you can modify the steps in various ways, and then stop recording, which will generate an html report with a full and formatted code snippet that can be inserted into your test method, and played back instantly. Custom interactable classes that are game or company-specific need to be manually added to the code for them to be recognized by the logic used in these tools. Both the Assistant and Recorder are imperfect. They should be considered to be in a Alpha/Beta stage of development. They may work perfectly for one game, or may require small modifications in other games.

    ### Dependency Architecture❖

    This window shows the relationships between tests in the DependencyClass and DependencyTest attribute system. View the order of test execution in relationship to those test that you've marked with these tags.

    ### Settings✎

    View and edit all keys in the TrilleonConfig.txt file through the editor window. Also, you can add and delete custom keys as needed. No need to find and edit the file manually.

    ### Additional Tools✙

    Find links to all Nexus editor windows here in one place, along with functionality that allows you to edit various parts of the Trilleon framework. For example, reorder the tabs as they appear in the header of the Nexus window.

## Nexus Sub Windows

    ### Test Run Manifest

    This window displays all tests currently being executed by a test run. Under each test, details on the execution of each can be expanded and viewed (incomplete). It can be viewed by selecting the expansion bar that appears on the Test View window while a test is executing. This window is not accessible if a test run is not currently in progress.

    ### Favorites

    If you find yourself running the same set of tests or classes often, why not save the list of tests you run as a favorite. You can simply launch these tests by selecting the "Favorite" which will appear in your category launch list after you save it. This subwindow appears when you select the "star" button at the top of your Test View window.

## Nexus Popup Windows

    ### Run Tests Alert

    This popup window appears when you launch tests from the Test View window. It only appears if the tests that you have selected contain dependencies not included in the test run already. All dependencies not already included in the test run will be presented to you. You can select all of them, some of them, or none of them to continue your test execution.

    ### Run Classes Alert

    This popup appears when you choose to run multiple classes. It shows all classes in your framework for you to select or deselect them in the run you are about to launch.

    ### Simple Alert

    This popup is a commonly-reused one that presents a very simply message that offers either a yes/no option choice, or a "continue" button.
    Console Message Details
    This is a special popup that appears when you double click automation console messages. It presents information on the console message metadata, along with the full message itself.

