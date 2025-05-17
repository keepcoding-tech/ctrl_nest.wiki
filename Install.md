# Linux

## Install Tools

Run the following commands to install the necessary tools for downloading.

```bash
sudo apt update -y
sudo apt upgrade -y
sudo apt install curl
sudo apt install git
```

## Install Mojo

Run the following commands to install the necessary tools for installing Mojolicious.

```bash
sudo apt install build-essential
sudo apt install cpanminus
```

`build-essential` → GCC, make, etc. (needed for compiling).  
`cpanminus` → A lightweight CPAN installer.

Run the following command to install `Mojolicious`, `Carton` and its Perl dependencies.

```bash
cpanm Mojolicious
cpanm Carton
```

And verify if it's the correct version with: `mojo version`.

## Install Node & NPM

We will use `NodeSource` for the latest LTS version.

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
sudo apt install nodejs
```

## Install PostgreSQL

# MacOS

## Install Tools

Run the following commands to install the necessary tools for downloading and installing software.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

This installs Homebrew, the package manager for macOS, and makes it available in your terminal session.

You can now install other essential tools:

```bash
brew install curl
brew install git
```

## Install Mojo

Run the following commands to install the necessary tools for installing Mojolicious.

```bash
brew install perl
brew install cpanminus
```

`perl` → Installs the latest Perl version (optional if you're fine with the system Perl).
`cpanminus` → A lightweight CPAN installer.

Run the following command to install Mojolicious, Carton, and its Perl dependencies:

```bash
cpanm Mojolicious
cpanm Carton
```

And verify if it's the correct version with: `mojo version`.

## Install Node & NPM

We will use Homebrew to install the latest LTS version of Node.js:

```bash
brew install node
```