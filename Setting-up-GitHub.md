## Creating a token

For the auditor to run, you need to pass in a personal access token (PAT) with the following permissions:

![github_token_permissions](https://user-images.githubusercontent.com/4614044/193810314-10a531ea-7d1d-40df-8502-d27e17093a21.png)

See [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) on how to create a PAT in GitHub. Once the token is created, you can export it as an environment variable and then pass it to the auditor (e.g., if you add `export GIT_TEST_TOKEN=<your token>` to `.bashrc/.zshrc` then you may pass the token to the auditor binary as such: `./bin/auditor --organization <your_org> --tokenName GIT_TEST_TOKEN`


## Setting up 2FA (Experimental)

To enable Two-Factor Authentication, we rely on [rsc/2fa](https://github.com/rsc/2fa). To set it up, follow the steps below:

 1. Install the agent via `go install rsc.io/2fa@latest`
 2. Add GitHub by running `2fa -add github` 
 3. During [GitHub's 2FA setup process](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication), at the “Scan this barcode with your app” step, click the “enter this text code instead” link.

<img width="816" alt="Screenshot 2022-10-04 at 12 38 06 PM" src="https://user-images.githubusercontent.com/4614044/193814683-758dbbf2-e53c-485a-a8f0-eb08caf9e2c4.png">

A window pops-up showing “your two-factor secret,” a short string of letters and digits. Add it to 2fa under the name github, typing the secret at the prompt:
```
$ 2fa -add github
2fa key for github: nzxxiidbebvwk6jb
```

 4. Invoke 2fa every time you use the tool as follows:
```shell
./bin/auditor --organization crashappsec --tokenName GIT_ADMIN --enableScraping --username $GH_SECURITY_AUDITOR_USERNAME --password "$GH_SECURITY_AUDITOR_PASSWORD" --otp `2fa github`
```

