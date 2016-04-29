# Dependencies

- `redis`
- `mysql/mariadb`
- `ansible` in `$PATH`
- `git` in `$PATH`

## Dependency installation with Docker

```
docker run -d --name=redisio -p 127.0.0.1:6379:6379 redis
docker run -d --name=mysql -p 127.0.0.1:3306:3306 mysql
```

# Install instructions

1. Download relevant binary from [Releases](https://github.com/ansible-semaphore/semaphore/releases) page
2. Run `./semaphore_platform_arch -setup`
3. Continue setup (see below for more detail)

## Setup

- Mysql credentials, format for host is: `ip:port` (defaults to `127.0.0.1:3306`)
- Redis connection in format of `ip:port`
- Playbook path - semaphore will store playbooks there

All parameters are required, setup will ask you if they are correct and if so, write them to `playbook-path/semaphore.json` which you can edit at any time. Playbook path defaults to `/tmp/semaphore` which will be auto-created. The setup script will also test all mysql and redis connections to see whether they work. It will also perform migrations and set up the initial user for you.