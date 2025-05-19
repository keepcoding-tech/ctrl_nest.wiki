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

Run the following commands to install `PostgreSQL` and it's dependencies.

```bash
sudo apt install -y \
  postgresql \
  postgresql-contrib \
  libpq-dev
```

<details><summary><strong>MacOS</strong></summary>

```bash
brew install postgresql
```

</details>

After the instalation, enable and start postgresql services.

```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

<details><summary><strong>MacOS</strong></summary>

```bash
brew services start postgresql
```

Check status:

```bash
brew services list
```

Initialize the default PostgreSQL database (Only needed if Homebrew didn't do it automatically.)

```bash
initdb /usr/local/var/postgres
```

</details>

Switch to the postgres user and create a database/user for your app:

```bash
sudo -u postgres psql
```

<details><summary><strong>MacOS</strong></summary>

```bash
psql postgres
```

</details>

```sql
-- Create a user with password
CREATE USER keepie WITH PASSWORD 'mypassword';

-- Create a database owned by the new user
CREATE DATABASE ctrl_nest OWNER keepie;

-- Grant all privileges
GRANT ALL PRIVILEGES ON DATABASE ctrl_nest TO keepie;
```

Then type `\q` to exit psql. Exit back to root user: `exit`

### ⚠︎ `psql` authentication

By default, local connections in `PostgreSQL` on Linux use peer authentication. To allow password login for your user:

1. Edit the `pg_hba.conf` file:

```bash
nano /etc/postgresql/16/main/pg_hba.conf
```

<details><summary><strong>MacOS</strong></summary>

```bash
nano /opt/homebrew/var/postgresql@16/pg_hba.conf
```

</details>

2. Change this line:

```conf
local   all             all                                     peer
```

to:

```conf
local   all             all                                     md5
```

<details><summary><strong>MacOS</strong></summary>

```conf
local   all             all                                     trust
```

to:

```conf
local   all             all                                     md5
```

</details>

3. Restart PostgreSQL:

```bash
sudo systemctl restart postgresql
```

<details><summary><strong>MacOS</strong></summary>

```bash
brew services restart postgresql
```

</details>

Now password-based login should work. Test the connection as your new user:

```bash
psql -U keepie -d ctrl_nest
```

<details><summary><strong>MacOS</strong></summary>

```bash
psql -U keepie -d ctrl_nest -h localhost
```

</details>
