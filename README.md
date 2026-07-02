# deployssh

A utility to deploy your SSH public key to a remote Linux host and automatically create a matching entry in your local `~/.ssh/config`, allowing for quick, passwordless SSH connections.

The remote user must already exist on the target system. The script installs your public key into that user’s `~/.ssh/authorized_keys` and does not require or use sudo.

## Why

- I connect to multiple servers on a daily basis. I was getting bored of typing out `ssh user@fqdn` every time.
- Are there easier ways to deal with problem? Yes. There are plenty of terminal / connection management applications out there. But this was way more fun to build! 
- lightweight terminal-native tool that keeps everything local
- Intergrates with the standard OpenSSH configuration.

## Features

- Installs your public key into the remote user's `authorized_keys`
- Deploys the key for the same user used to log in via SSH
- Creates or updates a managed block in `~/.ssh/config`
- Won't duplicate keys
- Won't duplicate SSH config entries
- Reads configuration from `~/.config/deployssh/.env`
- Does not generate SSH key pairs

## Supported Platforms

- ✅ Linux
- ✅ macOS
- ⚠️ Windows via WSL (untested)
- ❌ Native Windows is not supported


## Requirements
- Bash
- OpenSSH client
- An existing SSH key pair
- SSH access to the remote Linux host

## Installation
Clone the repository:

```bash

git clone git@github.com:Shiggles24/deployssh.git

```

Install the script (system wide):

```bash

sudo cp deployssh /usr/local/bin/

sudo chmod +x /usr/local/bin/deployssh

```

OR

```bash

sudo install -m 755 deployssh /usr/local/bin/deployssh

```

If you do not have `sudo` access, or you prefer to install the utility for your user only, you can install it into `~/.local/bin` instead:


```bash

mkdir -p ~/.local/bin
cp deployssh ~/.local/bin/
chmod +x ~/.local/bin/deployssh

```

Create the configuration directory:

```bash

mkdir -p ~/.config/deployssh

cp .env.example ~/.config/deployssh/.env

```

Edit the configuration:

```dotenv

PUBKEY_PATH="$HOME/.ssh/id_ed25519.pub"

PRIVATE_KEY_PATH="$HOME/.ssh/id_ed25519" 

```
If you're using a different SSH key name, please update these paths accordingly.

## Usage

```bash

deployssh

```

You'll be prompted for:

- Server hostname/IP

- Remote username – The existing user you want to log in as. The SSH key will be installed into this user's `~/.ssh/authorized_keys`. This user does **not** require `sudo`; they only need permission to manage their own home directory.

- Local SSH alias - This can be a short alias (for example `web01`) or a fully qualified domain name (FQDN). Using a short alias allows future connections using `ssh web01` instead of `ssh user@web01.example.com`.

## Example

```

Server (IP or hostname): web01.example.com

Remote username: spot

SSH shortname: web01

```

### How it works

If you enter:

```
Remote username: spot
```

The script will:

- Connect to the remote host as `spot`
- Install your public key into `/home/spot/.ssh/authorized_keys`
- Create or update a matching `Host` entry in your local `~/.ssh/config`

The script does **not** install keys for other users or use `sudo` on the remote host. If you need to provision SSH access for another account, consider using a configuration management tool such as Ansible.

Result:

```text

Host web01

    HostName web01.example.com

    User spot

    IdentityFile ~/.ssh/id_ed25519

    IdentitiesOnly yes

```

You can now connect with:

```bash

ssh web01

```

## Configuration

| Variable | Description |

|----------|-------------|

| `PUBKEY_PATH` | Public key to deploy |

| `PRIVATE_KEY_PATH` | Private key used in generated SSH config |

## Notes

The script manages only the section of `~/.ssh/config` between:

```text

# --- deployssh: <alias> ---

...

# --- end deployssh: <alias> ---

```

Existing entries outside these markers are never modified.

- The script is idempotent. Running it multiple times will not duplicate your SSH public key or the managed section of your `~/.ssh/config`.

