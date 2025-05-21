This page documents the instructions for cloning and installing the program and is heavily reading on the prevues page [install](https://github.com/keepcoding-tech/ctrl_nest/wiki).. so go back if you didn't followed those steps.

## Clone Repository

Go to a place with user permissions on your local machine and run this command:

```bash
git clone https://github.com/keepcoding-tech/ctrl_nest.git
```

This will clone the repository locally.

## Setup ENV Variables

Open the `.bashrc` file and insert the following variables at the end of it:

```bash
# === CtrlNest ==========================================================

# Mojolicious
export MOJO_SECRETS="SUPER_SECRET_STRING"

# PostgreSQL
export DBI_DSN="dbi:Pg:dbname=mydb"
export DBI_USER="myuser"
export DBI_PASS="mypass"

# =======================================================================
```

After that, source the file with: `source .bashrc`

## Install Dependencies

Go inside the repository and install all the CPAN modules using this command:

```bash
carton install
```

This can take a while, but you only have to run this once.

After all the modules are installed, any command that uses those modules will begin with `carton exec`

## Deploy Schema

Using the `script/db_handler.pl` file, run the following command to install the schema on your local database.

```bash
carton exec -- perl script/db_handler.pl install
```

This will create all the tables needed to run the program.

