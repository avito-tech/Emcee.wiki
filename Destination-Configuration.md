These objects describe the capabilities of each worker. Each worker must have its own destination configuration.

There are currently two fields:

- `destinationIdentifier`: a deployment destination identifier, usually matches hostname. [Read more about it here](https://github.com/avito-tech/Emcee/wiki/Deployment-Destination#identifier-string-optional).

- `numberOfSimulators`: how many iOS simulators destination can use to execute tests at the same time.

# Example 

```json
{
    "deploymentDestinationConfigurations": [
        {
            "destinationIdentifier": "test-runner01.example.com",
            "numberOfSimulators": 3
        },
        {
            "destinationIdentifier": "test-runner02.example.com",
            "numberOfSimulators": 6
        }
    ]
}
```

