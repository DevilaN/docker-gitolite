# Docker image for Gitolite

This image allows you to run a git server in a container with OpenSSH and [Gitolite](https://github.com/sitaramc/gitolite#readme).

Based on Alpine Linux.

## Quick setup

Create volumes for your SSH server host keys and for your Gitolite config and repositories

* Docker >= 1.9

        docker volume create --name gitolite-sshkeys
        docker volume create --name gitolite-git

* Docker < 1.9

        docker create --name gitolite-data -v /etc/ssh/keys -v /var/lib/git tianon/true

Setup Gitolite with yourself as the administrator:

* Docker >= 1.10

        docker run --rm -e SSH_KEY="$(cat ~/.ssh/id_rsa.pub)" -e SSH_KEY_NAME="$(whoami)" -v gitolite-sshkeys:/etc/ssh/keys -v gitolite-git:/var/lib/git jgiannuzzi/gitolite true

* Docker == 1.9 (There is a bug in `docker run --rm` that removes volumes when removing the container)

        docker run --name gitolite-setup -e SSH_KEY="$(cat ~/.ssh/id_rsa.pub)" -e SSH_KEY_NAME="$(whoami)" -v gitolite-sshkeys:/etc/ssh/keys -v gitolite-git:/var/lib/git jgiannuzzi/gitolite true
        docker rm gitolite-setup

* Docker < 1.9

        docker run --rm -e SSH_KEY="$(cat ~/.ssh/id_rsa.pub)" -e SSH_KEY_NAME="$(whoami)" --volumes-from gitolite-data jgiannuzzi/gitolite true

Finally run your Gitolite container in the background:

* Docker >= 1.9

        docker run -d --name gitolite -p 22:22 -v gitolite-sshkeys:/etc/ssh/keys -v gitolite-git:/var/lib/git jgiannuzzi/gitolite

* Docker < 1.9

        docker run -d --name gitolite -p 22:22 --volumes-from gitolite-data jgiannuzzi/gitolite

You can then add users and repos by following the [official guide](https://github.com/sitaramc/gitolite#adding-users-and-repos).

## Setup with Docker Compose

### 1. Configure environment

Copy the environment template and fill in your values:

        cp .env.dist .env

### 2. Initial Gitolite setup

Run the container once to initialize Gitolite with your SSH key. Replace the `SSH_KEY` value in `.env` with your public key, then run:

        docker compose run --rm gitolite

After setup is complete, remove `SSH_KEY` and `SSH_KEY_NAME` from `.env` (they are only needed on the first run).

### 3. Start the server

        docker compose up -d

### Environment Variables

| Variable | Description | Default |
|---|---|---|
| `SSH_PORT` | Host port to map to container port 22 (SSH) | `22` |
| `SSH_KEY` | SSH public key for initial Gitolite administrator setup | (empty) |
| `SSH_KEY_NAME` | Name for the SSH key used in Gitolite setup | `admin` |

### Data Directories

The following local directories are used for persistent data (listed in `.gitignore`):

| Directory | Purpose |
|---|---|
| `./ssh-keys` | SSH host keys (generated on first run) |
| `./git-data` | Gitolite data: keys, config, and repositories |
