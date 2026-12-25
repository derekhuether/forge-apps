# Atlassian Forge apps

Forge is Atlassian's platform for building apps that extend its cloud products. A Forge app can add a panel to a Jira work item, display a report on a Confluence page, or run a function when an event occurs. Atlassian hosts and scales the functions you deploy to Forge. Your app's `manifest.yml` defines how it connects to the product and which permissions it requests. [Forge platform overview](https://developer.atlassian.com/platform/forge/introduction/the-forge-platform/)

## Forge apps

- [Focus Roadmap](https://github.com/derekhuether/focus_roadmap) shows Atlassian Focus areas in Jira as a list or board. Repository access is required.

## What you need to build and test an app

- **An Atlassian account and a scoped API token.** In your account settings, create an API token with scopes and select **Forge** as the app. You'll use your account email and the token to sign in to the CLI.
- **A Developer Space.** Each new Forge app belongs to a Developer Space. Use one you already have access to, or create one in the Developer Console. [Developer Space setup](https://developer.atlassian.com/platform/forge/developer-space/create-developer-space/)
- **Node.js and npm.** Install a version the Forge CLI supports. For Node.js 22.x, use 22.23.4 or later in that series. For 24.x, use 24.22.1 or later in that series. [Current CLI requirements](https://developer.atlassian.com/platform/forge/getting-started/#set-up-node-js)
- **A cloud site for testing.** Use a site with the product your app extends and permission to install apps there. If you need a test site, the Forge CLI can provision a demo site for you.

## Build your first app

1. Install the CLI with `npm install -g @forge/cli` and check it with `forge --version`.
2. Run `forge login` and enter your Atlassian account email and scoped API token when prompted.
3. Run `forge create` and choose a starter template for your product, such as a Confluence macro.
4. Open the generated app directory and run `forge deploy` to upload the app to its development environment.
5. Run `forge install --demo-site` to test on a demo site. For an existing site, run `forge install` and follow the prompts.

For a walkthrough with examples, see [Atlassian's Forge getting started guide](https://developer.atlassian.com/platform/forge/getting-started/).

## License

This repository uses the [Apache License 2.0](LICENSE).
