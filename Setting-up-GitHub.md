## Creating a token

For the auditor to run, you need to pass in a personal access token (PAT) with the following permissions:

![github_token_permissions](https://user-images.githubusercontent.com/4614044/193810314-10a531ea-7d1d-40df-8502-d27e17093a21.png)

See [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) on how to create a PAT in GitHub. Once the token is created, you can export it as an environment variable and then pass it to the auditor (e.g., if you add `export GIT_TEST_TOKEN=<your token>` to `.bashrc/.zshrc` then you may pass the token to the auditor binary as such: `./bin/auditor --organization <your_org> --tokenName GIT_TEST_TOKEN`


## Setting up 2FA (Experimental)

To set it 2FA for this repo, follow the steps below:

1. Follow [GitHub's 2FA setup process](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication), but **at the “Scan this barcode with your app” step**, click the “enter this text code instead” link.

<img width="816" alt="Screenshot 2022-10-04 at 12 38 06 PM" src="https://user-images.githubusercontent.com/4614044/193814683-758dbbf2-e53c-485a-a8f0-eb08caf9e2c4.png">

A window pops-up showing “your two-factor secret,” a short string of letters and digits

2. Store this secret alongside other secrets/environment variables in your system. For instance you can add the following to your `~/.zshrc` or `~/.bashrc `
```
export GH_SECURITY_AUDITOR_OTP_SEED=nzxxiidbebvwk6jb
```

 3. Invoke 2fa every time you use the tool as follows:
```shell
./bin/auditor --organization crashappsec --tokenName GIT_ADMIN --enableScraping --enableStats --username $GH_SECURITY_AUDITOR_USERNAME --password "$GH_SECURITY_AUDITOR_PASSWORD" --otpSeed "$GH_SECURITY_AUDITOR_OTP_SEED"
```

