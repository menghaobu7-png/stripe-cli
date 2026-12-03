# Stripe CLI

![GitHub release (latest by date)](https://img.shields.io/github/v/release/stripe/stripe-cli)
![Build Status](https://github.com/stripe/stripe-cli/actions/workflows/release.yml/badge.svg)

The Stripe CLI helps you build, test, and manage your Stripe integration right from the terminal.

**With the CLI, you can:**

- Securely test webhooks without relying on third-party software
- Trigger webhook events or resend events for easy testing
- Tail your API request logs in real time
- Create, retrieve, update, or delete API objects

## Installation

Stripe CLI is available for macOS, Windows, and Linux.

### npm (macOS, Linux, Windows)

With Node.js 18 or later:

```sh
npm install -g @stripe/cli
```

Or run commands with `npx` without adding `stripe` to your `PATH`:

```sh
npx @stripe/cli login
```

### macOS

```sh
brew install stripe
```

### Linux

For Debian or Ubuntu:

```sh
curl -s https://packages.stripe.dev/api/security/keypair/stripe-cli-gpg/public | gpg --dearmor | sudo tee /usr/share/keyrings/stripe.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/stripe.gpg] https://packages.stripe.dev/stripe-cli-debian-local stable main" | sudo tee -a /etc/apt/sources.list.d/stripe.list
sudo apt update
sudo apt install stripe
```

For RedHat, Fedora, or CentOS, see the [installation instructions](https://stripe.com/docs/stripe-cli#install).

### Windows

With WinGet:

```sh
winget install Stripe.StripeCLI
```

With Scoop:

```sh
scoop bucket add stripe https://github.com/stripe/scoop-stripe-cli.git
scoop install stripe
```

### Docker

The CLI is also available as [`stripe/stripe-cli`](https://hub.docker.com/r/stripe/stripe-cli):

```sh
docker run --rm -it stripe/stripe-cli version
```

### Without a package manager

Download the latest release for your platform from the [GitHub Releases page](https://github.com/stripe/stripe-cli/releases/latest).

## Usage

Installing the CLI provides access to the `stripe` command:

```sh
stripe [command]
stripe [command] help
```

For a full reference, see the [Stripe CLI documentation](https://stripe.com/docs/cli).

## Telemetry

The Stripe CLI includes a telemetry feature that collects some usage data. See the [telemetry reference](https://stripe.com/docs/cli/telemetry) for details.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for details on developing the Stripe CLI. All contributions are governed by the [code of conduct](CODE_OF_CONDUCT.md).

## License

Copyright (c) Stripe. All rights reserved.

Licensed under the [Apache License 2.0](blob/master/LICENSE).
