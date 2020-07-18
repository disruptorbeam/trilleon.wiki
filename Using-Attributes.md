
# Using Attributes

There are a robust selection of C# member Attributes utilized throughout the Trilleon framework.They mostly are declared before tests and test support methods, and are used by the Test Runner (AutomationMaster.cs) to determine how it is expected to execute tests.The entire list of current Atributes appears below, with an explanation for their usage, and example code presented for usage cases that are not particularly straightforward.
Automation

The [Automation()] attribute is declared before any IEnumerator that is intended to be interpreted as a Test method.Without this attribute declared before your test methods, the Test Runner will not recognize a method as being a test. This Attribute expects a single argument that represents the Category name of your test. Category names are used to organize your tests under shared terms.For example, a suite of tests that test your game"s account/user functionality might warrant a Category name of "Account". Additionally, Trilleon recognizes a single branching path in the Category names of tests.This branching is denoted by adding a forward slash ("/") between two distinct names. This is intended to offer additional organization of tests that validate a chunk of closely related functionality. You may have many "Account" tests, but you may also wish to organize them into "Payment", "Settings", and "Personal Information" sub categories. In this example, you can add a Category name of "Account/Payment" to the payment-related "Account" tests. Then you can add "Account/Settings" to the settings-related tests; and so on. The most immediate and notable affect that this will have is how your tests are presented in the Nexus editor window"s Tests tab. You will see subcategories rendered in seperate foldouts under the main Category of tests. This can already be seen by expanding the suite of tests that exist "out-of-the-box" when you first added the framework.

**Tip**

You are not limited by how many Automation Attributes you apply to a single Test! This is despite a lack of an argument accepting string params. The reason for this is to enforce a certain organization, as adding multiple Category names in a single argument list presented problems in readability and editability of the tests.As with much of the framework, you can easily modify this if the standard rule enforcements in Trilleon are not to your liking.

### AutomationClass

The [AutomationClass] attribute is applied before a test class" declaration. This is required for the Test Runner to find test methods. This tag does not accept any arguments, and can only be applied once.

### DebugClass

The [DebugClass] Attribute is applied to framework validation classes(effectively like unit tests). This tag tells the Test Runner that this test class is to be ignored when running "All" tests.These tests can only be run when launching the associated tests directly by Category name.Associated classes will also not appear in any reporting or handling that does not explicitly request it.

### Deferr

The [Deferr] Attribute should be applied to special classes(or individual tests) that contain logic that should only run after ALL tests in the test run, that do not contain this Attribute, have been handled.This may be used in a manner opposite to DependencyClass ordering, where you mark special class(es) as having to run first if included in a test run.

### DependencyClass

The [DependencyClass()] Attribute is defined before a test class when the tests contained within must run in a certain pre-ordained order; if any of the tests within are included in the current test run.This tag takes a single integer argument (1 - X) that represents the order the class should run in. This Attribute works closely with the DependencyTest attribute to offer full control over the order that certain tests run.The Test Runner gathers a manifest of all requested tests and their dependencies before launching the actual test run.At this time, requested tests are ordered based on the DependencyClass attributes found on a test method"s Type. A detailed, human readable demonstration of this behavior is available in the Automation> Global> Tests> DependencyMasterTests.cs file. In short, marking a class with [DependencyClass(1)] will cause that class (and any other class sharing that DependencyClass ID) to have all of its tests grouped together for further inspection.From this group of tests, all tests lacking[DependencyTest(X)] attributes are ignored. Then, the remaining tests are ordered based on the ID provided by their [DependencyTest(X)] attributes.After this ordering is complete, the Test Runner will look for the next ID DependencyClass. If there is no[DependencyClass(2)], for example, then the Test Runner moves on from this ordering logic. If no DependencyTest tags are used under a DependencyClass test class, the tests contained within will simply be grabbed in aggregate and ordered first(or whatever supplied ID order), before classes lacking this Attribute are handled and assigned an order.

Additionally, if one test in this ordering of tests fails, the tests that run after it(only within the context of this explicit order) will automatically be Skipped by the Test Runner.This is a special failure state where a test does not actually run, and the user is notified that the test failed because a declared Dependency has failed.However, this behavior can be further manipulated.For example; it is possible to "Flag" the Test Runner so that the current test will not be Skipped if a Dependency has failed.This is explained in detail through the Test Runner Flag Attribute description.

**Tip**

This tag should be used sparingly, as it reduces flexibility in your framework and increases dependencies exponentially.Also, this DependencyArchitecture usage is referred to as "Master", as opposed to "Masterless", which is explained in the DependencyTest Attribute description. All Dependency-type Attributes are used by the Test Runner to find required tests that were not explicitly included in a test run command.

### DependencyTest

The [DependencyTest()] Attribute is an optional tag applied to[Automation()] test methods.This attribute accepts a single integer ID(1 - X) that represents the order this test will be run in. This order, however, is not as straightforward as the one described by The [DependencyClass()] tag. The DependencyTest Attribute can be used in conjunction with the DependencyClass attribute.It"s corresponding purpose and behavior, when used this way, is described above in the [DependencyClass()] description.

However, tests can still receive this tag, even if their test class does not contain a DependencyClass Attribute.When used in this manner, the Test Runner will order such tests in the supplied order, only within the context of this class. The Test Runner does not care about the order of this class in the context of all tests in the test run.This tests" class may be the last class handled and assigned an order by the Test Runner, for example. However, the Test Runner will assure that when ordering the tests in this class, that tests assigned a DependencyTest Attribute are ordered in the assigned manner (in relation to the other tests in this same class). For example: If this test class has 10 tests in it, and the 7th test (by order that they appear in the cs file), has a [DependencyTest(1)] tag applied to it, then that 7th test will ALWAYS be the first to run in relation to the other 9 tests in this class.

Additionally, if one test in this ordering of tests fails, the tests that run after it(only within the context of this explicit order) will automatically be Skipped by the Test Runner.This is a special failure state where a test does not actually run, and the user is notified that the test failed because a declared Dependency has failed.However, this behavior can be further manipulated.For example; it is possible to "Flag" the Test Runner so that the current test will not be Skipped if a Dependency has failed.This is explained in detail through the Test Runner Flag Attribute description.

**Tip**

When DependencyTest attributes are used in classes that do not contain a DependencyClass Attribute, the DependencyArchitecture usage is referred to as "Masterless".

### DependencyWeb

The [DependencyWeb()] Attribute can be applied to both tests classes and test methods.This tag accepts a string params argument of test method names that correspond to other tests anywhere within the framework.This tells the Test Runner that the current test cannot be executed until the supplied DependencyWeb tests have successfully completed.If any of the supplied tests have not run yet, the current test is deferred until later.If any of the supplied required tests have failed, the current test is immediately marked as "Skipped", to save execution time, and prevent failures caused by failures in another area of execution. However, this behavior can be further manipulated.For example; it is possible to "Flag" the Test Runner so that the current test will not be Skipped if a Dependency has failed.This is explained in detail through the Test Runner Flag Attribute description.

**Tip**

All Dependency-type Attributes are used by the Test Runner to find required tests that were not explicitly included in a test run command.These tests are automatically added to the test run, unless a user tells the Test Runner to ignore dependencies. Additionally, if the user is launching tests from the editor, Trilleon will present a list of calculated Dependencies to you when you launch tests. You can choose to included them all, a subset, or none of the presented tests. All Dependency-based logic is processed through several validation approaches to guarantee that proper usage has been maintained, and to clearly point out when and where a mistake has been made. For example, it is possible to create a "Circular Dependency" with DependencyWeb tag usage. In this example, you may have 10 tests with this tag applied; each declaring the previous test as its Dependency.For the tenth test in the set, you declare the first as a dependency, thus forming a loop of dependencies that cannot be executed by the TestRunner.This is the most complex failure possible when using the DependencyArchitecture in Trilleon.This is not caught by initial validation, but is caught and described in full by the Test Runner when it encounters such an error.

### FloatingDependency

The [FloatingDependency()] Attribute can be applied to any test method.It accepts a string params argument of test method names that represent tests that this method might require at some point in its execution. When declared in this manner, it tells the Test Runner that, should this test invoke the other declared test, that this other test should be treated purely as a support method.Any failures that occur are attributed to the current test"s execution and will not affect the other test"s reporting, were it to also execute as a test method at some other point in this test run.

### Ignore

The [Ignore()] Attribute can be applied to any test method.It requires a string argument that is the human-readable explanation for why this test is not to be run by the Test Runner. The most common reason for this is simply that the test is incomplete.If this test is included in the test run, it is considered a success; although it is still clearly marked as having been ignored, and the reason is presented in reports.

### Setup & SetUpClass & TearDown & TearDownClass

The [SetUp()], [SetUpClass()], [TearDown()], [TearDownClass()] Attributes can be applied to any IEnumerator.Once applied, they are the only accepted Attribute for that method.SetUpClass alerts the Test Runner that the associated IEnumerator should run only once, before the very first test is launched for that test class. SetUp alerts the Test Runner that the associated IEnumerator should run before every single test in the associated test class begins execution.TearDown alerts the Test Runner that the associated IEnumerator should run after every single test in the associated test class has completed execution.TearDownClass alerts the Test Runner that the associated IEnumerator should run only once, after the very last test is completed for that test class. The life cycle of this process is described further in the TestRunnerFlag Attribute section.

### Tag

The [Tag()] Attribute can be applied to any test method.It accepts a string params argument of messages that an automation test author wants to be seen by consumers of automation reports.These notifications may be contextual to specific tests, and important for understanding how best to consume the test results.

### TestRails

The [TestRails()] Attribute can be applied to any test method.It accepts an integer ID that represents an external TestRails test run.This attribute is required before test cases can be explicitly marked within the containing test. In TestRails, a test run is normally created before testing phases begin. These are copies of a test plan, where individual cases can be marked as pass/fail.However, at the time of implementation, there was no proper API for getting this newly-created TestRun ID from TestRails.It neccessitates creating a permanent test run with a hard-coded ID that is not marked as complete.Automation will constantly update this run with each status for an associated test id, each time the test runs.

### TestRunnerFlag

The [TestRunnerFlag()] Attribute can be applied to any test method where it is necessary to ignore SetUp/TearDown logic, or "Skip" logic for Dependency failures.In normal test execution, the lifecycle of a test involves more than just the test itself. When a new class is handled by the Test Runner, this is the order of method execution:

    1) SetUpClassGlobal() (located in GameMaster.cs)
    2) SetUpClass() (located in the test"s class)
    3) SetUp() (located in the test"s class)
    4) Test Method Is Executed
    5) TearDown() (located in the test"s class)
    5) TearDownClass() (located in the test"s class)
    6) TearDownClassGlobal() (located in GameMaster.cs)

With this in mind, passing in the corresponding Flag (enum) options, you can tell the Test Runner to skip any of these support methods.Supplying Flag.DependencyNoSkip will stop the Test Runner from marking the current test as Skipped, should one of its Dependencies fail. This will not prevent the Test Runner from deferring this test should one of its Dependencies not yet have run. Supplying Flag.TryCompleteAfterFail tells the Test Runner to continue execution of the test after an assertion failure. Additional assertions are ignored, but every command is attempted until test logic is completed.Supplying Flag.OnlyLaunchWhenExplicitlyCalled marks a test method as something the Test Runner should never execute unless it is explcitly supplied as part of a list of specified tests (or the only requested test). By default, this is only applied to the Debug test method, CauseHardCrashDuringTestRun(). This flag is likely only of use when writing game-specific debug tests that you do not want to live in the Global folder, but do not want to be included in general test runs.

### Validate

The [Validate()] Attribute can be applied to debug test methods.It accepts an Expect (enum) value that tells Test Runner validation logic that a certain outcome is expected and okay.For example, you may write a validation test that you intend to fail, so this tells validation logic to not only expect it to fail, but assert a problem when it does not fail.This Attribute has no effect on a test unless the test is declare as [Automation(Trilleon / Validate)] and is being executed under the context of Validation Phase 2.
