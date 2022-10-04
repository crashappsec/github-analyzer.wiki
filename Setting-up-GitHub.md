## Creating a token

For the auditor to run, you need to pass in a personal access token (PAT) with the following permissions:

![github_token_permissions](https://user-images.githubusercontent.com/4614044/193810314-10a531ea-7d1d-40df-8502-d27e17093a21.png)

See [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) on how to create a PAT in GitHub. Once the token is created, you can export it as an environment variable and then pass it to the auditor (e.g., if you add `export GIT_TEST_TOKEN=<your token>` to `.bashrc/.zshrc` then you may pass the token to the auditor binary as such: `./bin/auditor --organization <your_org> --tokenName GIT_TEST_TOKEN`