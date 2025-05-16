# Linux

Run the following commands to install the necessary tools for downloading.

```bash
sudo apt update -y
sudo apt upgrade -y
sudo apt install curl
sudo apt install git
```

### Install Mojo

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

### Install Node

We will use `NodeSource` for the latest LTS version.

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
sudo apt install nodejs
```

