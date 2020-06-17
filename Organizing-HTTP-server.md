Since Emcee is a distributed test runner, it will need various artifacts (app bundle, test bundle, etc.) in order to run tests. These artifacts will be fetched as needed to different worker machines, so they should be available for fetch any time after you schedule tests for execution.

In Avito, we use TeamCity as CI, and Artifactory as build artifacts storage. Below are our practices of organizing the storage.

1. TeamCity build that builds iOS app and tests ZIPs these artifacts individually:

 - `Avito.app` is zipped into `Avito.app.zip` 

 - `Avito.app/Plugins/UnitTests.xctest` bundle is zipped into `UnitTests.xctest.zip`.

 - `UITests-Runner.app` (XCT runner app) bundle is zipped into `UITests-Runner.app.zip`

2. Unique build id is generated using `$ uuidgen`, e.g. `E8CED8E8-DE83-46FE-AEE2-0A503E1C90C8`

3. The artifacts above is uploaded to Artifactory server under `build id` folder: `http://artifactory.example.com/ios-builds/E8CED8E8-DE83-46FE-AEE2-0A503E1C90C8/Avito.app.zip#Avito.app` (and `UnitTests.xctest.zip`, `UITests-Runner.app.zip`, etc.)

4. Then test arg file is generated using the URLs unique to that particular build.

This flow allows to distinguish one build from others, avoid overwriting build artifacts from one build by artifacts from other build (Emcee caches URL contents on worker and it is important to not change URL contents). Zipping artifacts individually allows to speed up the download process: if you have multiple test targets, workers will only fetch artifacts that are required to run tests, and won't fetch artifacts that are not related to execution of a particular test.