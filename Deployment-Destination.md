This model is defined by [DeploymentDestination.swift](https://github.com/avito-tech/Emcee/blob/master/Sources/Models/DeploymentDestination.swift) source file.

This model describes a machine that is capable of running Emcee and execute tests. It can be used to describe where to spawn Emcee worker process or where to start shared queue Emcee process.

# Fields

## `identifier: String`, optional

A string with a unique identifier of the machine. If this field is missing, hostname will be used as unique identifier. You will refer this field when configuring per-machine capabilities in queue server configuration (e.g. this machine can run 5 simulators max.)

## `host: String`, required

A hostname. Used by Emcee to connect to that host via SSH using port, login and password.

## `port: Int`, required

Defines on what port Emcee should look for SSH daemon. Usual value is `22`.

## `username: String`, required

SSH username

## `password: String`, required

SSH password

## `remoteDeploymentPath: String`, required

Defines *absolute* remote path. Emcee will use it to upload itself to this path. This path should be accessible by the `username`.