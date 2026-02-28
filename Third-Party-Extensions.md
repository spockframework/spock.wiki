# A list of third-party Extensions for Spock:

## Mocking

* [spock-mockable](https://github.com/joke/spock-mockable) Make private/final/static methods/classes from java mockable via byte-buddy.
* [spock-mockfree](https://github.com/sayweee/spock-mockfree) Enable mocking for private/final/static methods, final classes, and final fields.
* [spock-deepmock](https://github.com/joke/spock-deepmock) Deep mocking for nested objects. `DeepMock()` and `GroovyDeepMock()`.
* [spock-subjects-collaborators-extension](https://github.com/marcingrzejszczak/spock-subjects-collaborators-extension) - Collaborator injection to Subjects

## Miscellaneous
* [weld-spock](https://github.com/weld/weld-testing/tree/master/spock) The primary goal of this project is to provide simple and fast tools for CDI unit/component testing. 
* [spock-junit5](https://github.com/xvik/spock-junit5) Provides JUnit 5/6 (Jupiter) extensions support for Spock (2): allows using JUnit 5/6 extension in Spock (like it was with JUnit 4 rules in Spock 1). For JUnit 6 the repository provides a separate artifact.
* [spock-spring-dubbo-extension](https://github.com/zhangfanghui8/spock-spring-dubbo-extension) - Solve the problem that the member variables of the Java class containing the annotation @reference cannot be mocked.[PR#1141](https://github.com/spockframework/spock/pull/1141)
* [spock-override](https://github.com/thecodesmith/spock-override-extension) - Override or ignore inherited Spock feature methods 
* [spock-scope-extension](https://github.com/mkutz/spock-scope-extension) - an extension to mark tests as belonging to a (set of) scopes (e.g. a global feature or a major aspect of the application) 
* [spock-genesis](https://github.com/Bijnagte/spock-genesis) - Mostly lazy data generators for property based testing using the Spock test framework 
* [arquillian-testrunner-spock](https://github.com/arquillian/arquillian-testrunner-spock) - The Spock Arquillian Extension opens up for the beauty of Spock tests running in-container using Arquillian with full EJB, Resource and CDI injection.
* [Testcontainers Spock](https://www.testcontainers.org/test_framework_integration/spock/) extension for [Testcontainers library](https://www.testcontainers.org), which allows to use Docker containers inside of Spock tests.
* [Agorapulse Testing Libraries](https://agorapulse.github.io/testing-libraries/#_spock) - Agorapulse Testing Libraries also provides some Spock extensions - `@Detached` to attach detached mocks (superseded by `@AutoAttach`) and `@OverrideParentsFeatures` to skip feature methods in parents
* [spock-thenclose-extension](https://gitlab.com/mwhipple/spock-thenclose-extension) An extension for Spock which allows running some code implicitly at the end of a feature
* [spock-screen-recorder](https://github.com/iskrenyp/spock-goodies/tree/master/spock-screen-recorder) - allows to record video of your test execution. A common use case for this lib is when Spock is glued with Geb for an E2E functional testing suit.
* [spock-slack-reporter](https://github.com/iskrenyp/spock-goodies/tree/master/spock-slack-reporter) - allows to notify team mates on Slack after each test run
* [spock-outputcapture](https://github.com/joke/spock-outputcapture) Captures the Output of System.out and System.err. `@OutputCapture localLogs` or `@Shared @OutputCapture globalLogs`.
* [spock-order-extension](https://github.com/1and1/spock-order-extension) Gives the opportunity to define the order between specs and its parent.
* [tapestry-spock](https://github.com/apache/tapestry-5/tree/master/tapestry-spock) Provides support for Tapestry injections in Spock specifications.
* [spock-ignoreuntil](https://github.com/timyates/spock-ignoreuntil) This library adds an new Spock annotation `@IgnoreUntil` that requires a UTC date up to 30 days in the future. After that time, by default, it will fail the build...


***

## Superseded Extensions 

* ~~[spock-global-unroll](https://github.com/szpak/spock-global-unroll) - automatically enables parametrized tests unrolling in the whole project~~ (superseded in Spock 2.0 by unrolling enabled by default)
* ~~[spock-retry](https://github.com/anotherchrisberry/spock-retry) - retry failed tests~~ (superseded by `@Retry` in Spock 1.2)
* ~~[temp-directory](https://github.com/robfletcher/spock-extensions) - manages temporary directories for tests~~ (superseded by built-in `@TempDir` extension in Spock 2.0)
