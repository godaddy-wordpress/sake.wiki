# Getting Started

## 0. Setting up your environment

Add the following entries to your `.bash_profile` (or `.zprofile` if you use zsh):

```sh
export GITHUB_USERNAME="yourusername"
export GITHUB_API_KEY="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
export DROPBOX_PATH="~/Dropbox (SkyVerge)/"
```

Alternatively, you can create a `.env` file in the plugin repo root directory. This works for both single- and multi-plugin repos. The entries in the `.env` file will override any variables set in your bash profile. This is mostly useful when developing and testing sake itself.

Note: Please make sure to **not** commit any `.env` files to the plugin repo.

```
GITHUB_USERNAME="alternativeusername"
GITHUB_API_KEY="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
DROPBOX_PATH="~/Dropbox (SkyVerge)/"
```

## 1. Installing Node.js

### Check if Node.js is already installed
If you already have Node.js, you can skip to step 2. To check if Node is already installed, open a new Terminal or Console window and type:

```sh
node -v
```

If `vx.xx.xx` is returned, you're good to go. If you see an error like `command not found`, Node.js is not installed on your system. Note that Sake requires node 8.9.4+

### Download and Install
[Download](http://nodejs.org/download/) an installer for your platform and follow the on-screen instructions to install.

Alternatively you can use [Homebrew](http://brew.sh/) on OS X to install:

`$ brew update && brew install node`

## 2. Installing sake

Sake needs to be installed for each plugin repo you're working with, although only once for multi-plugin repos.
We'll use Node's package manager (NPM) to install Sake. Type the following in your command-line tool of choice.

```sh
cd path/to/project/
npm i skyverge/sake # this should only be run on repo that is not using sake yet
npm update # run this when you've cloned an existing plugin repo that already is using sake
```

This will install the `sake` command locally, allowing it to be run from the repo directory with `npx`, ie `npx sake config` 