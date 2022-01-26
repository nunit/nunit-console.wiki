**Latest Release:** [3.14.0](https://github.com/nunit/nunit-console/releases/tag/3.14.0) - 15 January, 2022
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
**Next Planned Release:** [3.15.0](https://github.com/nunit/nunit-console/milestone/20) - No date set

#### General Priorities

1. Working as effectively and efficiently as possible given that all team members are pretty busy right now. We will try to use everyone's time wisely by focusing on one major feature at a time and releasing it.

2. Finding more volunteers to work on the project.
   > __All:__ please suggest folks you may know, especially those working in areas we don't already cover well.

3. Cleaning up our code base so it's easier to work with.

4. Delivering the final features for the 3.x series and then switching to 4.0 development.

#### Work in Progress

1. Removing Services from Engine Core and reducing its size
   * Two removed: DomainManager, InProcessTestRunnerFactory
   * Two remaining: ExtensionService, DriverService

2. Creating a Net 6.0 Agent
   * Convert CI to use VS2022
   * Review dependencies. Update NSubstitute, possibly others


