All our agents are pluggable extensions, build separately from the engine. Unsurprisingly, they references to the engine. While the engine doesn't actually reference any agents, it depends on them in other ways that create a kind of circularity in practice. This page is about how we deal with this circularity when an engine update requires updating the agents as well.

### How the Engine Depends on Agents

Each agent consists of two parts. A launcher assembly and the agent assembly itself, packaged as separate assemblies. The launcher is the actual extension and is loaded by the engine. For this to work, both engine and launcher must reference compatible versions of the engine api. In general, we try to make only backward compatible changes to the API but no occasion this isn't possible. The actual agent assembly is package with all the necessary dependencies and should not cause compatibility problems so long as agents are loaded in a separate process from the engine itself, as is the case in the V4 beta.

The real dependency problem is that we normally test all releases of the engine and console with a set of agents. If an update invalidates the existing agents, those tests cannot be run. We may end up in a situation where we can't release an engine update because we can't run tests on the agents AND we can't release new agents that depend on the updated engine, because the updated engine has not been released.

### Workaround

The TestEngineRunner project, which builds both the console runner and the engine, has a private commandline option, `--engine-only`. This setting affects the Package target so that only the engine and its dependencies are packaged. All components are actually built to avoid errors, but in packaging the various runner packages are skipped so that the run is able to complete without loading any agents.

This option is only useful in a local build, so all steps must be completed locally. You must work on your own system and ensure yourself that the change to the engine is working correctly and that all unit tests pass. Then...

1. Merge the changes into your local copy of the main branch.
2. Commit the changes locally, but do not push them to GitHub.
3. Use the `build` script build, test, package and publish your changes to MyGet: `build -t Test -t Publish --engine-only`
4. Switch to the repository of one of the bundled agents, reference the build you just completed and make any other changes needed.
5. Build, test and publish the updated engine in the usual way. That is, you should push changes, create a PR and merge normally.
6. Repeat steps 4 and 5 for the other bundled agents.

Once these steps are completed, you should go back to the engine, update the versions of the agents bundled with it and go through the normal release process. This will rebuild both the engine and the runners and get them back in sync. As soon as possible, you should do the same for each of the agents.

And yes, we did everything twice. Hopefully, this won't be needed too often.