This model is defined by [DeploymentDestination.swift](https://github.com/avito-tech/Emcee/blob/master/Sources/Deployer/DeploymentDestination.swift) source file.

This model describes a machine that is capable of running Emcee and execute tests. It can be used to describe where to spawn Emcee worker process or where to start shared queue Emcee process.

# Fields

## `workerId: String`

A string with a unique identifier of the machine. You will refer this field when configuring per-machine capabilities in queue server configuration (e.g. this machine can run 5 simulators max.)

## `host: String`

A hostname. Used by Emcee to connect to that host via SSH using port, login and password.

## `port: Int`

Defines on what port Emcee should look for SSH daemon. Usual value is `22`.

## `username: String`

SSH username

## `authentication: Object`

- to use password auth: `{"authentication": {"password": "<YOUR PASS>"}}`

- to use private key at arbitrary location: `{"authentication": {"keyPath": "/local/path/to/key.file"}}`

- **In version 15 and later**: to use private key file inside user's `~/.ssh/`: `{"authentication": {"filename": "key.file"}}`

## `remoteDeploymentPath: AbsolutePath`

Defines *absolute* remote path. Emcee will use it to upload itself to this path. This path should be readable and writable by the `username`.