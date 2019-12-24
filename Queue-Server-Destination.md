This file is described by [DeploymentDestination.swift](https://github.com/avito-tech/Emcee/blob/master/Sources/Models/DeploymentDestination.swift) source file. 

It defines where to start shared queue server.

Currently only first destination is respected. So, if first destination is unreachable, the queue will fail to start, no fallback will happen.

[Read more about deployment destinations](https://github.com/avito-tech/Emcee/wiki/Deployment-Destination).