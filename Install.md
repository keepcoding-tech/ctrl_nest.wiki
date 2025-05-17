## Install Tools

Run the following commands to install the necessary tools for downloading.

<details><summary><strong>MacOS</strong></summary>

This documentation assumes that your MacOS system has `brew` installed and functional.  
Check out the official [website](https://brew.sh) to learn how to install and use it.

</details>

```bash
sudo apt update -y
sudo apt upgrade -y
sudo apt install curl
sudo apt install git
```

<details><summary><strong>MacOS</strong></summary>

```bash
brew update
brew upgrade
brew install curl
brew install git
```

</details>

## Install Mojo & Carton

Run the following commands to install the necessary tools for installing Mojolicious.

```bash
sudo apt install build-essential
sudo apt install cpanminus
```

<details><summary><strong>MacOS</strong></summary>

A little word about `build-essential` for MacOS:

> **If you do not plan to build Debian packages**, you don't need this package. Starting with `dpkg` (>= 1.14.18) this package is required for building Debian packages. This package contains an informational list of packages which are considered essential for building Debian packages. This package also depends on the packages on that list, to make it easy to have the build-essential packages installed.

```bash
brew install cpanminus
```

</details>

`build-essential` → GCC, make, etc. (needed for compiling).  
`cpanminus` → A lightweight CPAN installer.

Run the following command to install `Mojolicious`, `Carton` and its Perl dependencies.

```bash
cpanm Mojolicious
cpanm Carton
```

<details><summary><strong>MacOS</strong></summary>

You might need to run the following commands with `sudo`.

```bash
cpanm Mojolicious
cpanm Carton
```

</details>

And verify if it's the correct version with: `mojo version`.

## Install Node & NPM

We will use `NodeSource` for the latest LTS version.

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
sudo apt install nodejs
```

<details><summary><strong>MacOS</strong></summary>

```bash
brew install nodejs
```

</details>

And verify the version with `node -v` and `npm -v`.

## Install PostgreSQL