## Background

When generating the project config file `azure.yaml` during `azd init`, AZD always associates the yaml schema by inserting the `# yaml-language-server: $schema=XXX` on the top line, so that user can leverage the ability provided by [yaml language server](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) for validation, auto-completion, and hover support.

We have been enhancing the java analyzer to support more resource types. Also, the customer can manually edit the `azure.yaml` file when the auto-generated one by `azd init` does not meet the requirement. So, the following sections will guide how to update the `azure.yaml` schema.

## Steps

