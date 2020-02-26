Test Arg File is a JSON file that describes a test plan, or a job. You pass it via `--test-arg-file` argument. It is required to:

- perform a runtime dump
- schedule tests onto a shared queue

# Schema

JSON schema is defined by [TestArgFile.swift](https://github.com/avito-tech/Emcee/blob/master/Sources/TestArgFile/TestArgFile.swift) file. 

Root fields:

- `priority: Int` - a priority of a job, an `Integer` number with range from `0` to `999`. Jobs (tests) with higher priority execute before the jobs with lower priority. 
- `testDestinationConfigurations: Array` - this is an array of objects that describe the outputs per test destination. More details below.
- `entries: Array` - a list of entries, each entry describes a set of tests to be executed. Usually you will have 1 or 2 entries: e.g. one for UI tests, and another one for unit tests.

## `entries`

Each entry describe test bundle and tests that you'd like to execute. The fields are described below.

### `buildArtifacts`

This is an object which describes build artifacts. Its content depends on type of tests you want to execute, you can [read more here](https://github.com/avito-tech/Emcee/wiki/Build-Artifacts-and-Test-Types). 

The fields are:

- `appBundle`: the location of a ZIP file with application bundle (`.app`). This is *optional* field, you don't need it if you want to execute Logic tests

- `runner`: the location of a ZIP file with `XCTRunner` app (e.g. `TargetName-Runner.app`). This is *optional* field, it is required only when you want to run UI tests.

- `xcTestBundle`: the description of test bundle. This is *required* field for all types of tests. You must set an object with the following structure to this field:

```json
{
    "xcTestBundle": {
        "runtimeDumpKind": "appTest OR logicTest",
        "location": "http://host/file.zip#path/to/TestBundle.xctest"
    }
}
```

  When you specify `runtimeDumpKind` as `logicTest`, the runtime dump will be ran in logic test mode. This is fast as it does not require iOS Simulator environment to be present. If your entry point has access to UIKit or any other technology that requires iOS Simulator environment, you must specify `appTest` in `runtimeDumpKind` field. This will boot iOS Simulator in order to perform runtime dump.

- `additionalApplicationBundles`: this is an array of all possible apps your tests may refer to. This is required field for all types of tests, and if your tests do not deal with other apps, simply pass empty array here (`[]`). Otherwise, if your Xcode project has multiple buildable apps, and if your tests require them to be launched during test execution, you must pass here locations to ZIP archive for each required app. This field is quite similar to `appBundle`, it kind of extends it to support multiple apps.

Below is a complete JSON for build artifacts that can be used to run UI tests:

```json
{
    "appBundle": "http://example.com/build/E8CED8E8-DE83-46FE-AEE2-0A503E1C90C8/MyApp.zip#MyApp.app",
    "runner": "http://example.com/build/E8CED8E8-DE83-46FE-AEE2-0A503E1C90C8/MyAppUITests-Runner.zip#MyAppUITests-Runner.app",
    "xcTestBundle": {
        "runtimeDumpKind": "logicTest",
        "location": "http://example.com/build/E8CED8E8-DE83-46FE-AEE2-0A503E1C90C8/UITests.xctest.zip#UITests.xctest"
    },
    "additionalApplicationBundles": []
}
```

Note that URLs to ZIP archive contain reference to the underlying files. You can read more about this on [URL Handling page](https://github.com/avito-tech/Emcee/wiki/URL-Handling).

### `environment`

Defines test environment variables. Emcee does not read Xcode project or scheme settings, so you'll have to fill this field as needed.

### `numberOfRetries`

How many times failed tests should be attempted to run again. Allows to deal with flakiness. If you pass `0` (zero) here, Emcee will run test only once, that is, it will perform a single attempt to run test.

### `scheduleStrategy`

Defines how array of tests will be split into buckets. Possible values:

- `individual` - Emcee will create a single bucket for each test in job. Thus, if you want to run 5 tests, and you have 5 workers, each worker is likely to pick a single test.

- `equallyDivided` - Emcee will split job into "number_of_workers" buckets. If you have 5 workers and your job has 200 tests, Emcee will create buckets with `200 / 5 = 40` tests in each. Thus, if tests are more or less the same, each worker will run similar amount of work.

- `progressive` - Emcee will load-balance workers, allowing you to distribute work evenly across all workers and utilize all workers as much as possible. If you have 200 tests and 5 workers, Emcee will create buckets with variable test count in each bucket, and whenever worker becomes free, it will pick a next bucket with smaller number of tests in it. Thus, all workers are likely to finish their tests more or less around the same time.

- `unsplit` - Emcee will create a single bucket for the whole job. Thus, a worker will receive the whole job.

### `simulatorSettings`

Object describes what settings should be applied to the simulators when running tests on them. [Read more about this feature here](https://github.com/avito-tech/Emcee/wiki/Simulator-Settings).

### `testDestination`

This object defines what device and runtime to use to run tests. The format is self-explanatory:

`{"deviceType": "iPhone X", "runtime": "11.3"}`

### `testTimeoutConfiguration`

This object describes timeouts for each test in a job. The fields are:

- `singleTestMaximumDuration` - maximum test duration in seconds. This is required field.
- `testRunnerMaximumSilenceDuration` - maximum duration of silence of the runner process (fbxctest/xcodebuild) in seconds. For shorter tests (e.g. 5 minutes) you may set it equal to `singleTestMaximumDuration`, but if you have long running tests, you may want to set it to shorter amount. Thus, if runner process does not output anything to stdout/stderr, Emcee will fail the tests because of runner stall.

### `testType`

Defines test type. The possible values are:

- `logicTest` - these tests a being run under `xctest` process environment, they do not require app to be running
- `appTest` - these tests are being run under your app environment, that is, the app itself becomes a test hosting app. This is suitable for gray/white box tests
- `uiTests` - these tests are being run under `XCTRunner.app` process and they use IPC to communicate with main app. This is suitable for XC UI tests. Black box testing.

### `testsToRun`

This *array* defines a list of predicates that will define a list of tests to run. You may pass the following values:

- `{"predicateType": "allProvidedByRuntimeDump"}` - this will run all tests in `xctest` bundle. Usually you'll want to use this kind of predicate. You just pass an array with this single object in it.

- `{"predicateType": "testName", "singleTestName": "TestClassName/testMethod"}` - this will run a single test `TestClassName/testMethod`. You can pass multiple objects of this kind and tell Emcee a concrete list of tests to execute.

This field allows you to setup a flexible test plan, e.g. you can repeat tests in it to make Emcee run a single test multiple times.

### `simulatorControlTool`

Describes a tool to control simulators (create, boot, delete, shutdown). Possible values are: 

- `{"toolType": "fbsimctl", "location": "http://example.com/fbsimctl.zip"}` - tells Emcee to use provided `fbsimctl` binary.
- `{"toolType": "simctl"}` - tells Emcee to use `xcrun simctl` under `DEVELOPER_DIR`.

### `testRunnerTool`

Describes a tool that allows Emcee to run tests on a booted simulator. Currently only `fbxctest` is fully supported. Example values: 

- `{"toolType": "fbxctest", "fbxctestLocation": "http://example.com/fbxctest.zip"}` - tells Emcee to use the provided `fbxctest` binary.

- `{"toolType": "xcodebuild"}` - this mode is currently not supported.

### `simulatorOperationTimeouts`

Specifies simulator operation timeouts and controls automatic simulator shutdown feature. Example value:

```json
{
    "simulatorOperationTimeouts": {
        "create": 20,
        "boot": 180,
        "shutdown": 20,
        "delete": 20,
        "automaticSimulatorShutdown": 60
    } 
}
```

These timeouts will be applied to a corresponding calls to `fbsimctl`/`xcrun simctl`.

### `developerDir`

Controls what Xcode environment should be used when running tests. The fields are:

- `developerDir`: Emcee will use this setting to find Xcode. It will then append `DEVELOPER_DIR` environment to all invocations. Defining a correct Xcode environment is important for stabilizing tests.

  - You can use `{"kind": "current"}` to make Emcee use current Xcode version defined by `xcode-select -p`. This is okay if you have only a single Xcode installed on your workers.

  - It is better to specify required Xcode version explicitly. Use `{"kind": "useXcode", "CFBundleShortVersionString": "11.2.1"}` to make Emcee look for Xcode 11.2.1 (in this case) and fail if such Xcode does not exist.

## `testDestinationConfigurations`

You may specify `testDestinationConfigurations: []` if you don't want to have a specific outputs to be generated. Otherwise, specify a pair of `test destination` and `report output` objects. Emcee will iterate over test results and create a separate Junit for each test destination.

Example below tells Emcee to create 2 distinct Junit reports: one for tests executed on iPhone X@11.3 simulator, and another one for tests executed on iPhone SE@10.3:

```json
{
    "testDestinationConfigurations": [
        {
            "testDestination": {"deviceType": "iPhone X", "runtime": "11.3"},
            "reportOutput": {"junit": "/iphone_x_11_3.junit.xml"}
        },
       {
            "testDestination": {"deviceType": "iPhone SE", "runtime": "10.3"},
            "reportOutput": {"junit": "/iphone_se_10_3.junit.xml"}
        }
    ]
}
```

## `pluginLocations`

This is an array of URLs to ZIP archives with `.emceeplugin` bundles. Emcee will start plugins for this set of tests. Plugins will run on the workers. You can [learn more](https://github.com/avito-tech/Emcee/wiki/Plugins) about plugins.

```json
{
    "pluginLocations": [
        "http://example.com/plugins/my_tms_plugin.zip#tms.emceeplugin"
    ]
}
```

If you don't have any plugins, just pass an empty array (`[]`).

# Test Arg File Example

```json
{
	"entries": [{
		"testsToRun": [
			{"predicateType": "allProvidedByRuntimeDump"}
		],
		"testDestination": {
			"deviceType": "iPhone 7", "runtime": "11.3"
		},
		"numberOfRetries": 5,
		"environment": {
			"SOME_ENV": "it will be available in tests via ProcessInfo.processInfo.environment"
		},
		"testType": "logicTest",
		"buildArtifacts": {
			"xcTestBundle": {
				"location": "http://example.com/file.zip#FunctionalTests.xctest",
				"runtimeDumpKind": "logicTest"
			},
			"additionalApplicationBundles": []
		},
		"toolResources": {
			"simulatorControlTool": {
				"toolType": "fbsimctl",
				"location": "http://example.com/fbsimctl.zip"
			},
			"testRunnerTool": {
				"toolType": "fbxctest",
				"fbxctestLocation": "http://example.com/fbxctest.zip"
			}
		},
		"toolchainConfiguration": {
			"developerDir": {
				"kind": "useXcode",
				"CFBundleShortVersionString": "11.2.1"
			}
		},
		"scheduleStrategy": "progressive",
		"simulatorSettings": {
			"simulatorLocalizationSettings": null,
			"watchdogSettings": null
		},
		"testTimeoutConfiguration": {
			"singleTestMaximumDuration": 20,
			"testRunnerMaximumSilenceDuration": 20
		},
                "pluginLocations:" []
	}],
	"priority": 500,
	"testDestinationConfigurations": []
}
```