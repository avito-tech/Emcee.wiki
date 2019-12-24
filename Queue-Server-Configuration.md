This configuration is described by [QueueServerRunConfiguration.swift](https://github.com/avito-tech/Emcee/blob/master/Sources/LocalQueueServerRunner/QueueServerRunConfiguration.swift) source file. It defines how workers and queue operate.

# Sample JSON Contents

```json
{
    "analyticsConfiguration": {},
    "auxiliaryResources": {
        "plugins": [],
        "toolResources": {
            "simulatorControlTool": {
                "location": "http://example.com/fbsimctl_20191211T234407.zip",
                "toolType": "fbsimctl"
            },
            "testRunnerTool": {
                "fbxctestLocation": "http://example.com/fbxctest_20191211T234407.zip",
                "toolType": "fbxctest"
            }
        }
    },
    "checkAgainTimeInterval": 30,
    "reportAliveInterval": 30,
    "deploymentDestinationConfigurations": [
        {
            "destinationIdentifier": "test-runner01.example.com",
            "numberOfSimulators": 3
        },
        {
            "destinationIdentifier": "test-runner02.example.com",
            "numberOfSimulators": 6
        }
    ],
    "queueServerTerminationPolicy": {
        "caseId": "afterBeingIdle",
        "period": 3600
    },
    "workerDeploymentDestinations": [
        {
            "host": "test-runner01.example.com",
            "password": "password",
            "port": 22,
            "remote_deployment_path": "/Users/USER/remote_ui_tests.noindex/",
            "username": "USER"
        },
        {
            "host": "test-runner02.example.com",
            "password": "password",
            "port": 22,
            "remote_deployment_path": "/Users/USER/remote_ui_tests.noindex/",
            "username": "USER"
        }
    ]
}

```