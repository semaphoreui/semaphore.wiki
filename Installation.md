# Dependencies

- `MySQL >= 5.6.4/MariaDB >= 5.3`
- `ansible` in `$PATH`
- `git` in `$PATH`

## Dependency installation with Docker

```
docker run -d --name=mysql -p 127.0.0.1:3306:3306 mysql
```

# Install instructions

1. Download binary for your OS from [Releases](https://github.com/ansible-semaphore/semaphore/releases) page
2. Run `./semaphore_* -setup`
3. Continue setup (see below for more detail)

## Setup

- Mysql credentials, format for host is: `ip:port` (defaults to `127.0.0.1:3306`)
- Playbook path - semaphore will store playbooks there

All parameters are required, setup will ask you if they are correct and if so, write them to `playbook-path/semaphore.json` which you can edit at any time. Playbook path defaults to `/tmp/semaphore` which will be auto-created. The setup script will also test all mysql connections to see whether they work. It will also create the database if it doesn't exist, perform migrations and set up the initial user for you.

# Running

The `PORT` environment variable can be used to change the port on which semaphore listens. Defaults to 3000.