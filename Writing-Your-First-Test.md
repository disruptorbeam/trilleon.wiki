# Writing Your First Test

First, create a file under Automation > Game > Core > Tests. The file name must end in"Tests". For example:"ExampleFeatureTests.cs". The following code can go into your new file. Also, I highly recommend that you look at the example project and "game" provided at the top level of the repo to see extensive example tests of all kinds. 

## Code

`using UnityEngine;`
`using System. Collections;`

`namespace TrilleonAutomation {`

`[AutomationClass]`
`public class ExampleFeatureTests : MonoBehaviour {`

`[SetUpClass]`
`public IEnumerator SetUpClass() {`

`yield return null;`

`}`

`[SetUp]`
`public IEnumerator SetUp() {`

`yield return null;`

`}`

`[Automation("Example Feature")]`
`public IEnumerator MyFirstAutomationTestCanComplete() {`

`yield return StartCoroutine(Q.assert.IsTrue(true, "This will pass."));'
`yield return StartCoroutine(Q.assert.IsTrue(false, "This will fail."));'
`yield return null;`

`}`

`[TearDown]`
`public IEnumerator TearDown() {`

`yield return null;`

`}`

`[TearDownClass]`
`public IEnumerator TearDownClass() {`

`yield return null;`

`}`

`}`

`}`

This is a very basic shell of a test class. The approach will be mostly familiar to you if you have ever used Selenium, or most other popular test frameworks(even Unit Test frameworks). One major difference is that all test methods and supporting methods(Setup/TearDown etc. ) must be both "public" and type "IEnumerator". Since this is a return type, you must return a value. Since we have not added any logic, the placeholder "yield return null;" is used so that the code can compile. The reason we must use IEnumerator type methods is because our automation code should not and cannot interfere with normal game code execution.

**Tip**
(For those readers who do not fully understand IEnumerators, here is a quick and over-simplified explanation) A program typically has a single thread that executes all functionality in code that it is directed to execute. This means that, under most circumstances, a program would not be able to run two seperate actions at once. Two characters would not be able to move on the screen at once without multithreading, asynchronous processing, or IEnumerator execution. The first two aforementioned approaches allow two threads to execute two seperate chunks of code at the same time. Eventually, the threads wait at some point for the still-executing thread to meet at some prescribed point, and then they merge back into one. This may cause some problems, though. You must plan for situations where one thread performs logic or stores data that the other thread relies on. If thread A looks for this information before thread B can satisfy the requirements, you have what is called a "race condition". This could get out of hand in a game with so many moving parts. Unity utilizes IEnumerator's instead.

The IEnumerator (Coroutine) is NOT multithreading or asynchronous. There is still a single thread. However, the single game thread moves through all IEnumerators that are currently being executed, and it executes the code up until the first yield statement. It then jumps to the next IEnumerator; and the next. It does this until all coroutines have been handled, and it returns to the first IEnumerator, to launch the next block of code up until the next yield statement. What this effectively does is runs code for many different Monobehaviours across the entire game in each frame, making it seem as if all this logic is running asnychronously, as far as the human eye can tell.

Since our test code is running alongside the game code, it needs to share the thread with the game code. This is why all test logic outside of simple helper methods and properties need to use IEnumerators.

There are various supporting methods around our single shell test, MyFirstAutomationTestCanComplete(). You may choose to leave them, but for now, you can remove SetUpClass(), TearDown(), and TearDownClass(). Let's start off simple. Think of your current game code. What is the first thing a user must do once we press the Play button on the editor? For sake of demonstration, let's take that first step, and put it in our new test class' Setup() method. It is most likely that the first action a user must take is some sort of "select" action. Whether they must enter some username/password to login, or they must press a "Play" button on the home screen. Let's have automation select some Button or InputField etc.

First, let's find the name of the object in the hierarchy window. You can do this manually, or you can use a Trilleon tool to help you find it quickly. If your selectable item inherets from the Selectable abstract class provided by the UnityEngine dll, then it should automatically be detectable by the Trilleon framework. If not, you may need to add the custom class to the AutomationRecorder.cs logic so that the framework can detect it and attach a listener. Assuming this is a GameObject class provided by Unity, or extending one provided by Unity, you will be ready to use the Auto Select feature in Trilleon. Go to the Nexus editor window and select the red circle tab along the top list of tabs. This is the "Generator" window. Inside this window, you will see two sub-tabs. By default, the "Assistant" sub-tab is selected. This is the one we want. You will see an option called "Hierarchy Autoselect" which is currently set to "Off". Go ahead and click that option to turn it "On". You will need play mode to be active for this option to be togggled on.
What this does is attach listeners to all objects that Trilleon expects to be interactable. This light-weight listener captures various events, and processes them in some manner, based on various choices made from the Nexus Generator window. In this case, all it will do is detect a click, and automatically highlight the object we clicked in the Unity Hierarchy window. Go ahead and click the object you want use to interact with first. With the GameObject highlighted, you do not have to go through the process of finding where this visible object is hiding in the hierarchy. So all we need from this GameObject currently is its name.

If the name you have copied is generic, and likely to be reused throughout your game, we will want to take pains to guarantee that the object automation finds is the correct GameObject. I recommend you find some direct parent object that is uniquely named, and does not have any other objects sharing the exact same name of the object we are trying to click. Once you have this unique parent object (if you need it), copy its name too. Now we can search for and click the GameObject using Trilleon. It is important to note that, by default, the Click method will search for objects with names that contain the search string you specified. If you expect that the name MUST match the one provided exactly, provide an extra argument "false". Keep in mind that this is not how you will ultimately write the automation code in your test framework. You will want to use TestObjects that will organize access to GameObjects under some unique, master Class/Parent Object. For the sake of learning how the framework works, though, let's write the automation code as follows into our SetUp() method.

**Code**

`//If you"ve decided the object to click has a sufficiently unique name, use this method.`
`[SetUp]`
`public IEnumerator SetUp() {`

`GameObject firstClickableObject = Q.driver.Find(By.Name, "NAME_OF_CLICKABLE_OBJECT_YOU_COPIED");`
`yield return StartCoroutine(Q.driver.Click(firstClickableObject, "Click first object in SetUp method."));`

`}`

`//If you needed a unique parent object to search under, use this method instead.`
`[SetUp]`
`public IEnumerator SetUp() {`

`GameObject uniqueParentObject = Q.driver.Find(By.Name, "NAME_OF_UNIQUE_PARENT_OBJECT_YOU_COPIED");`
`GameObject firstClickableObject = Q.driver.FindIn(uniqueParentObject, By.Name, "NAME_OF_CLICKABLE_OBJECT_YOU_COPIED");`
`yield return StartCoroutine(Q.driver.Click(firstClickableObject, "Click first object in SetUp method."));`

`}`

We now have the first line of assertable code in our test. All actions, by default, assert that they can perform the requested action on an object. If the above object cannot be clicked during execution of SetUp(), then the test queued to execute directly after it completes will automatically fail on that assertion. If you want an action NOT to fail if it cannot complete, simply use "Try" instead (Q.driver.Try.Click()). Let's add another actionable line of code to the test itself. Preferabbly, perform an action that our last action makes possible. For example, if our last click selected a menu, let's perform an action on something we expect to appear in the menu we've opened. Repeat the process described above, and enter that Click command into MyFirstAutomationTestCanComplete(). If you are trying to manipulate an InputField, you can use SendKeys() instead of Click().

**Tip**

If the click performend in SetUp() results in type of loading screen, we likely will need to add a wait so that the next object is available before we try to interact with it. Here is an example: "yield return StartCoroutine(Q.driver.WaitFor(() => Q.driver.Find(By.Name, "NAME_OF_OBJECT_WE_WANT_TO_CLICK") =! null));" Perhaps the object we are searching for above is always in the hierarchy, but we need to wait for it to be activated. Instead of the above, let's do this: "yield return StartCoroutine(Q.driver.WaitFor(() => Q.driver.IsActiveVisibleAndInteractable(Q.driver.Find(By.Name, "NAME_OF_OBJECT_WE_WANT_TO_CLICK"))));" The same consideration goes for our assertion in the next step.

Now let's add our own assertion. To keep it simple, let's assert that some object must be active, visible, and interactable after our last click. Choose another Button or InputField (etc) that is on the screen after we have performed our last action in MyFirstAutomationTestCanComplete(). Once you have the object's name, add this code:

**Code**

`GameObject someOtherClickableObject = Q.driver.FindIn(uniqueParentObject, By.Name, "NAME_OF_ANOTHER_CLICKABLE_OBJECT");`
`Q. assert. IsActiveVisibleAndInteractable(someOtherClickableObject, "This other GameObject should be interactable after previous click.");.`

Great. Now you are ready to run this test. Stop your editor if it is in play mode and compile the code. Once the code is finished compiling, you will see a new Category and Test in the Nexus window under the Tests tab (default/first tab). Above the reserved category, there should now be a Category called "Example Feature". Select it to expand the list. Our test,"MyFirstAutomationTestCanComplete", should appear under it. You can launch the test by selecting the run status icon to the left of the test name. A new test will show a grey diamond, which indicates a lack of any previous run result. Selecting this will automatically launch that test. Alternatively, you can select the test name itself. This will display a test details box where the Test Run Status Module normally renders. In this box is a green triangle. Selecting that will also launch the test. It is also possible to select the Category drop down. Under this, you will see our new Category is listed. Selecting "Go" would run all tests with this Category name. Right now, this is the only test using that name. Also, you can select'subset", and select/deselect which tests you want to run from the list of tests that share this Category name. (Multiple allows you to run 1 - X number of Categories in one test run).

**Tip**

You can also launch the test via the Cheat/Command Console, provided by default in Trilleon. To open this feature, select the "tilde" key ( ` ) with a keyboard, or by swiping up with three fingers on devices. This will display the console. In the input field, type "rt *MyFirstAutomationTestCanComplete", and press "Enter". This will launch our test. Note that the asterisk differentiates Category names from Test names. To launch a category, the same syntax is used, sans the asterisk. For more information, view the Command Console wiki.
Next, we can customize and extend our new framework!
