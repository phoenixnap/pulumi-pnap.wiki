Pulumi requires authentication credentials to manage and provision Bare Metal Cloud resources. Go to the [Authentication](https://github.com/phoenixnap/pulumi-pnap/wiki/Authentication) wiki page to learn how to set up these credentials.

## Install Pulumi

Run the official installation script to install the Pulumi CLI.

```
curl -fsSL https://get.pulumi.com | sh
```

## Verify the installation

Verify that the installation was successful by running the `version` command.

```
pulumi version
v3.6.0
```

## Installing the Pulumi pnap provider

This package is available in many languages in standard packaging formats.

### Node.js (Java/TypeScript)

```
npm install pulumi-pnap

yarn add pulumi-pnap
```

### Python

```
pip install pulumi-pnap
```

### Go

```
$ go get github.com/phoenixnap/pulumi-pnap/sdk/go/...
```

Go to the [Example usage](https://github.com/phoenixnap/pulumi-pnap/wiki/Example-usage) wiki page to learn about resource configurations.