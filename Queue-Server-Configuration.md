This configuration is described by [QueueServerConfiguration.swift](https://github.com/avito-tech/Emcee/blob/master/Sources/LocalQueueServerRunner/QueueServerConfiguration.swift) source file. It defines how workers and queue operate.

# Keys

## `globalAnalyticsConfiguration`

### Graphite

This is a JSON object. It configures analytics services that Emcee can use to report various events.

To enable reporting to graphite, add `graphiteConfiguration` as below:

```json
{
    "globalAnalyticsConfiguration": {
        "graphiteConfiguration": {
            "socketAddress": "graphite.example.com:2111",
            "metricPrefix": "your.own.emcee.graphite.prefix"
        }
    }
}
```

Replace `graphite.example.com:2111` with your graphite address and port, and set your own graphite metric prefix instead of `your.own.emcee.graphite.prefix`. Read more about Graphite events [here](https://github.com/avito-tech/Emcee/wiki/Graphite).

### Statsd

Some metrics are logged into Kibana, but some metrics can only make sense when they are logged into Statsd. Configuration is very similar to Graphite though:

```json
{
    "globalAnalyticsConfiguration": {
        "statsdConfiguration": {
            "socketAddress": "statsd.example.com:1234",
            "metricPrefix": "your.own.emcee.graphite.prefix"
        }
    }
}
```

### Kibana

To enable reporting to graphite, add `kibanaConfiguration` as below:

```json
{
    "globalAnalyticsConfiguration": {
        "kibanaConfiguration": {
            "endpoints": ["endpoint01.kibana.example.com", "endpoint02.kibana.example.com"],
            "indexPattern": "your-index-pattern"
        }
    }
}
```

### No Analytics - No Problems

If you don't want any analytics, provide an empty JSON object:

```json
{
    "globalAnalyticsConfiguration": {}
}
```

## `checkAgainTimeInterval`

`checkAgainTimeInterval` defines how often workers poll the queue for buckets to execute. Use a value of `30` seconds.

## `queueServerDeploymentDestination`

Defines where a queue should be looked for, or where it should be started in case if it needs to be started. 

```json
{
    "queueServerDeploymentDestination": {
        "host": "example.com",
        "port": 22,
        "username": "ssh login",
        "password": "ssh password",
        "remoteDeploymentPath": "/path/to/working/dir/"
    }
}
```

## `workerDeploymentDestinations`

This is an array of computers that will be used as Emcee workers. The computer that is running shared queue can also be Emcee worker.

Each element of this array describes how Emcee can reach the computer. 

This is an array of [Deployment Destination objects](https://github.com/avito-tech/Emcee/wiki/Deployment-Destination).

## `workerSpecificConfigurations`

This is map from worker id to [Worker Specific Configuration object](https://github.com/avito-tech/Emcee/wiki/Worker-Specific-Configuration).

```json
{
    "workerSpecificConfigurations": {
        "worker1.example.com": {"numberOfSimulators": 3},
        "worker2.example.com": {"numberOfSimulators": 2},
    }
}
```

## `queueServerTerminationPolicy`

Defines when queue server will automatically terminate itself.

Detailed explanation is given on [Queue Termination Policy page](https://github.com/avito-tech/Emcee/wiki/Queue-Termination-Policy).
