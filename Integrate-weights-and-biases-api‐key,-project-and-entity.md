- [Sign up in weights and biases](#sign-up-in-weights-and-biases)
- [Add weights and biases variables to environment](#add-weights-and-biases-variables-to-environment)

To track and log our model training process we use **weights and biases**. To set up your own weights and biases project, please follow these steps.

## Sign up in weights and biases

Use this link - [Weights and Biases](https://wandb.ai/site) to create your account, project and get API key.

## Add weights and biases variables to environment 

Add the following keys to your `~/.zshrc` file (for MacOS) or `~/.bashrc` file (for Ubuntu)

```shell
export WANDB_API_KEY="<your_api_key>"
export WANDB_PROJECT="<your_project_name>"
export WANDB_ENTITY="<your_entity/user_name>"
```