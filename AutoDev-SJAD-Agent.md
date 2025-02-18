This doc is to record the test results of using a new SJAD agent based on AutoDev framework.

## Set up

Follow this [README.md](https://dev.azure.com/devdiv/OnlineServices/_git/AutoDev?path=/node/README.md) to set up the environment.
1. Install pnpm: `npm install -g pnpm`
2. Build: `pnpm run clean:build`

## Prompts and Model

See prompts in the draft PR: https://dev.azure.com/devdiv/OnlineServices/_git/AutoDev/pullrequest/611722
Currently use `o3-mini` model, also we can switch to `gpt-4o`.

## Test Results

Each test case will write the generated `azure.yaml` into the expected file, see above PR.

### 
