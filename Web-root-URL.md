You can specify custom web root URL during setup Semaphore or via config file.

Webroot URL can be useful if you want to use Ansible by the subpath, for example: http://youdomain.com/semaphore. In this case your `config.json` should looks like:
```
{
  ...
  "web_host": "http://youdomain.com/semaphore",
  ...
}
```