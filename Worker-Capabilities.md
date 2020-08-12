Worker Capabilities allows you constraint tests execution onto specific subset of workers that are capable of executing them.

E.g. if some of your workers have only Xcode version A, others have only Xcode version B, and others have installed both Xcode A and B, you can schedule tests to be executed on workers that have Xcode B installed.

Emcee worker exposes installed Xcode versions via capabilities named `emcee.dt.xcode.<Xcode_version>`, e.g. `emcee.dt.xcode.11_5`.

You can specify worker capability constraints in test arg file for each entry:

```json
{
    "workerCapabilityRequirements": [{
        "name": "emcee.dt.xcode.11_5",
        "constraint": {
            "type": "not", "value": {"type": "absent"}
        }
    }]
}
```

Another example - execute tests on workers without Xcode 11.4:

```json
{
    "workerCapabilityRequirements": [{
        "name": "emcee.dt.xcode.11_4",
        "constraint": {
            "type": "absent"
        }
    }]
}
```

Xcode capability allows to perform Xcode migration and upgrade processes on your farm.

Additional worker capabilities may be exposed later.