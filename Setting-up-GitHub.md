<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Creating Personal Access Token](#creating-personal-access-token)
- [Creating GitHub App](#creating-github-app)
  - [Using in CI](#using-in-ci)
  - [Using in CLI](#using-in-cli)
- [Setting up 2FA (Experimental)](#setting-up-2fa-experimental)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Creating Personal Access Token

For the auditor to run, you need to pass in a personal access token (PAT) with
the following permissions:

![github_token_permissions](https://user-images.githubusercontent.com/4614044/193810314-10a531ea-7d1d-40df-8502-d27e17093a21.png)

See [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)
on how to create a PAT in GitHub. Once the token is created, you can export it
as an environment variable and then pass it to the auditor (e.g., if you add
`export GIT_TEST_TOKEN=<your token>` to `.bashrc/.zshrc` then you may pass the
token to the auditor binary as such: `./bin/auditor --organization <your_org>
--tokenName GIT_TEST_TOKEN`

## Creating GitHub App

Official GitHub App [docs](https://docs.github.com/en/developers/apps/getting-started-with-apps/about-apps).

PATs are very easy to setup however they have some disadvantages:

- they represent a person
- the person they represents needs to have all necessary permissions within an
  org (practicaly needs to be an admin in the org)
- as PAT represents a person, it has all permissions of that person, including
  all orgs that person is a member of. Therefore PAT permissions are not very
  well scoped.

GitHub applcations solve these issues by allowing to scope access tokens
to an organization directly, not people. That is done by installing GitHub
application within an org which then allows to create GitHub access tokens
tied to that application installation. This makes using GitHub Apps especially
useful if you would like to run auditor in CI.

As we currently do not offer hosted GitHub application, you will need to create
and install private application within your org by following steps below:

1.  [Create GitHub App](https://docs.github.com/en/developers/apps/building-github-apps/creating-a-github-app).
    App should have these permissions:
    - Organization (all read-only)
      - Administration
      - Members
      - Self-hosted runners
      - Webhooks
    - Repo (all read-only)
      - Metadata
1.  Note `App ID` of the created app
1.  [Add Private Key for the App](https://docs.github.com/en/developers/apps/building-github-apps/authenticating-with-github-apps#generating-a-private-key)
1.  [Install app](https://docs.github.com/en/developers/apps/managing-github-apps/installing-github-apps)
    within your org.
1.  Note installation ID (from the URL):

    ```
    https://github.com/organizations/{orgid}/settings/installations/{installtion-id}
    ```

### Using in CI

To generate app access token in GitHub actions you can use
[action-github-app-token](https://github.com/marketplace/actions/action-github-app-token).
You will need to:

- save app id as github action secret
- save private key as github action secret

### Using in CLI

Official GitHub CLI does not support creating application tokens but we can use
[obtain-github-app-installation-access-token](https://github.com/dtinth/obtain-github-app-installation-access-token):

```shell
export GITHUB_APP_ID={from above}
export GITHUB_INSTALLATION_ID={from above}
export GITHUB_PRIVATE_KEY={path to .pem file}
export GH_SECURITY_AUDITOR_TOKEN=$(
    npx obtain-github-app-installation-access-token \
        --appId=$GITHUB_APP_ID \
        --installationId=$GITHUB_INSTALLATION_ID \
        --privateKey=$GITHUB_PRIVATE_KEY
)
```

## Setting up 2FA (Experimental)

To set it 2FA for this repo, follow the steps below:

1.  Follow [GitHub's 2FA setup process](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication),
    but **at the “Scan this barcode with your app” step**, click the “enter
    this text code instead” link.

    <img width="816" alt="2FA code" src="https://user-images.githubusercontent.com/4614044/193814683-758dbbf2-e53c-485a-a8f0-eb08caf9e2c4.png">

    A window pops-up showing “your two-factor secret,” a short string of
    letters and digits

1.  Store this secret alongside other secrets/environment variables in your
    system. For instance you can add the following to your `~/.zshrc` or `~/.bashrc`:

    ```shell
    export GH_SECURITY_AUDITOR_OTP_SEED=nzxxiidbebvwk6jb
    ```

1.  Invoke 2fa every time you use the tool as follows:

    ```shell
    github-analyzer \
        --organization crashappsec \
        --token "$GH_SECURITY_AUDITOR_TOKEN" \
        --enableStats \
        --enableScraping \
        --username "$GH_SECURITY_AUDITOR_USERNAME" \
        --password "$GH_SECURITY_AUDITOR_PASSWORD" \
        --otpSeed "$GH_SECURITY_AUDITOR_OTP_SEED"
    ```
