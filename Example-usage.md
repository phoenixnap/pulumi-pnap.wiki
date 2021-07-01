Pulumi will automatically create the necessary files for managing Bare Metal Cloud resources. Navigate to the project's folder and you'll find the following files:

- `Pulumi.yaml` - contains details about the project
- `Pulumi.dev.yaml` - configuration values for the stack you initialized
- `index.ts` - main Pulumi program that defines your stack resources

### Example `Pulumi.yaml`

```yaml
name: webserver-pnap
description: An simple Bare Metal Cloud server.
runtime: typescript
```

### Example `index.ts`

This Pulumi program is configured to deploy a Bare Metal Cloud server instance `s1.c1.medium` in the Phoenix data center with the Ubuntu operating system running on it.

```typescript
import * as pnap from "@pulumi/pnap";

let server = new pnap.Server("test-server", {
    hostname: "test-server",
    description: "This is a test Bare Metal Cloud server for typescript",
    location: "PHX",
    os: "ubuntu/bionic",
    type: "s1.c1.medium",
    sshKeys: ["ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDF9LdAFElNCi7JoWh6KUcchrJ2Gac1aqGRPpdZNowObpRtmiRCecAMb7bUgNAaNfcmwiQi7tos9TlnFgprIcfMWb8MSs3ABYHmBgqEEt3RWYf0fAc9CsIpJdMCUG28TPGTlRXCEUVNKgLMdcseAlJoGp1CgbHWIN65fB3he3kAZcfpPn5mapV0tsl2p+ZyuAGRYdn5dJv2RZDHUZBkOeUobwsij+weHCKAFmKQKtCP7ybgVHaQjAPrj8MGnk1jBbjDt5ws+Be+9JNjQJee9zCKbAOsIo3i+GcUIkrw5jxPU/RTGlWBcemPaKHdciSzGcjWboapzIy49qypQhZe1U75 user2@111.111.111.111"],
});

export let ip = server.hostname;
```
## :warning: Required resource properties

These resource properties must be defined before deploying the stack. 

- `hostname` - hostname for the server
- `location` - data center location of the server
- `os` - operating system that will be installed automatically
- `type` - server instance name you want to deploy
- `sshKeys` - one or more SSH keys because password logins are disabled by default

## Deploying the stack

To deploy this particular stack, run this command:

```
pulumi up
```

This command will evaluate your program and deploy the Bare Metal Cloud resources you have specified. You will see a preview of the changes that will be made. 

## Server resource properties

In the above `index.ts` file, the ***pnap*** provider is specified as well as the `Server` resource. 

```typescript
let server = new pnap.Server(...)
```

For a detailed list of all the `Server` resource properties, visit the [Server resource properties](https://github.com/phoenixnap/pulumi-pnap/wiki/Server-resource-properties) wiki page. 