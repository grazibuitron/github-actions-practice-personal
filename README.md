# GitHub Actions Practice
A practice repo for learning how to build and trigger GitHub Action workflows

**Overview:** Here, I familiarized myself with GitHub Action workflows. I learned about YAML files, GitHub Actions, and the structure of a workflow. I began with creating a practice action to get familiar with the workflow set up and structure. My original approach was to have my workflow call out to Copilot using the Copilot CLI since the code seemed more intuitive. It required specific Copilot Requests permissions that I did not have for the fine-grained PAT, so instead I pivoted to using the GitHub Models API which could work with the built-in workflow token for authentication. 

**Task:** Create a GitHub Action (YAML file) that...
1. Triggers on a pull request  
2. Calls out to GitHub Copilot  
3. Asks Copilot something simple  
4. Logs the response

## Workflows

### Copilot Practice Action (practiceWorkflow.yml)

- first file to practice making a basic workflow
- only works with manual trigger (workflow_dispatch)
- prints Hello World to confirm the workflow runs

### Ask Copilot CLI for a Joke (callCopilotCLI.yml)

- file to call to Copilot using **GitHub Copilot CLI** (initial approach)
- triggers on a pull request to main but can also be triggered manually for testing
- uses **Copilot CLI** to ask Copilot to tell a joke
- requires Node set up since Copilot CLI is a Node package
- authenticates using a fine-grained PAT as a repository secret
- Copilot Requests permission not yet enabled at org level - required for PAT authentication

### Ask Copilot a Joke (callCopilotAction.yml)

- working workflow that asks Copilot to tell a joke using **GitHub Models**
- triggers on a pull request to main, also has button to manually trigger workflow in GitHub actions tab
- calls **GitHub Models API** directly using `curl` with a built-in workflow token for authentication
- uses `models: read` permission to authorize API request
- asks GPT-4.1 for a programming joke and prints the response to the Actions log
- uses `jq` to parse the JSON response and extract the joke
- link to GitHub Models API documentation referenced: https://docs.github.com/en/rest/models/inference?apiVersion=2026-03-10




