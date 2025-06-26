First things first — let’s get the basics out of the way. The stuff you need to do… well, anything.

<details><summary><strong>MacOS</strong></summary>
<br>

We’re assuming you’ve got `brew` already singing on your system.
If not, head over to the [brew website](https://brew.sh/) and get cozy with it.

<br>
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

<br>
</details>

---

## Install Mojo & Carton

The following commands will install all the necessary tools to download and run `Mojolicious`

```bash
sudo apt install build-essential
sudo apt install cpanminus
```

<details><summary><strong>MacOS</strong></summary>

A word about `build-essential` on Mac:

> Spoiler: you don’t need it unless you’re planning to bake Debian packages from scratch. On Linux, it pulls in GCC, make, and other pointy things needed for compiling, but on Mac, you only need the xcode-command-line-tools, which are downloaded automatically when you install `Homebrew`.

```bash
brew install cpanminus
```

<br>
</details>

* `build-essential` → Your compiler toolbox (GCC, make, etc.).
* `cpanminus` → Minimalistic, no-nonsense CPAN installer. No drama, just modules.

Next, let's install Mojolicious and Carton the easy way — with `cpanm`. Trust the camel.

```bash
cpanm Mojolicious
cpanm Carton
```

<details><summary><strong>MacOS</strong></summary>

You *might* need `sudo` if your system plays hard to get.

```bash
cpanm Mojolicious
cpanm Carton
```

<br>
</details>

Then check if everything’s wired up correctly:

```bash
mojo version
```

---

## Install Node & NPM

Because even Perl devs occasionally reach for JavaScript. We're going for the latest LTS via NodeSource — stable and predictable, like `strict` and `warnings`.

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
sudo apt install nodejs
```

<details><summary><strong>MacOS</strong></summary>

```bash
brew install nodejs
```

<br>
</details>

Quick sanity check:

```bash
node -v
npm -v
```

---

## Install PostgreSQL

Time to set up the elephant in the room. Run the following commands to install PostgreSQL and it's dependencies.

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

<br>
</details>

After the instalation, fire it up with:

```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

<details><summary><strong>MacOS</strong></summary>

```bash
brew services start postgresql
```

And check if the elephant’s walking:

```bash
brew services list
```

Sometimes you need to initialize the DB manually:

```bash
initdb /usr/local/var/postgres
```

<br>
</details>

Now hop into `psql` to set up a user and database for your app:

```bash
sudo -u postgres psql
```

```sql
-- Create a user with password
CREATE USER myuser WITH PASSWORD 'mypass';

-- Create a database owned by the new user
CREATE DATABASE mydb OWNER myuser;

-- Grant all privileges
GRANT ALL PRIVILEGES ON DATABASE mydb TO myuser;
```

Then type `\q` to exit. If you're in as `postgres`, type `exit` to return to your shell.

---

### ⚠️ `psql` authentication

By default, PostgreSQL on Linux uses *peer* authentication. That means it only trusts you if your OS user matches your DB user — not always handy. To allow password login for your user:

1. Open the `pg_hba.conf` config file:

```bash
nano /etc/postgresql/16/main/pg_hba.conf
```

<details><summary><strong>MacOS</strong></summary>

```bash
nano /opt/homebrew/var/postgresql@16/pg_hba.conf
```

<br>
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

If you see `trust` instead of `peer`, change that to `md5` too.

```conf
local   all             all                                     trust
```

to:

```conf
local   all             all                                     md5
```

<br>
</details>

3. Restart PostgreSQL so it picks up the new rules:

```bash
sudo systemctl restart postgresql
```

<details><summary><strong>MacOS</strong></summary>

```bash
brew services restart postgresql
```

<br>
</details>

Now you should be able to connect using:

```bash
psql -U myuser -d mydb
```

### ✅ Fix: Symlink `postmaster` to `postgres`

We're using `Test::PostgreSQL`, which expects a `postmaster` binary, but starting with ***PostgreSQL 8.0***, the binary was renamed to `postgres`. 

To satisfy this dependency, you can create a symbolic link:

```bash
sudo ln -s /usr/lib/postgresql/16/bin/postgres /usr/lib/postgresql/16/bin/postmaster
```

This allows any tool or process looking for `postmaster` to transparently use the `postgres` binary instead.

Give yourself a high five — the stack’s alive. 🐫✨