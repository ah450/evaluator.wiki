For use with [Responder](https://github.com/ah450/responder)

Don't forget to replace content of angle brackets

pre_pull.sh
```bash
systemctl stop evaluator.service
exec sudo -i -u <user> -H sh - << eof
cd evaluator
kill `cat </absolute/path/to/evaluator/repo>/tmp/pids/sidekiq.pid`
eof

```
pull.sh
```bash
exec sudo -i -u <user> -H sh - << eof
cd evaluator
git pull
bundle install
rbenv rehash
bundle exec rake db:migrate
cd client
npm install
npm run deploy
eof
```
post_pull.sh
```bash
systemctl start evaluator.service
name=$(date '+%Y-%m-%d-%H-%M-%S')
exec sudo -i -u <user> -H sh - << eof
cd evaluator
tar -czf "$name.logs.tar.gz" log
truncate -s 0 log/production.log
truncate -s 0 log/sidekiq.log
truncate -s 0 log/thin.<port1>.log
truncate -s 0 log/thin.<port2>.log
truncate -s 0 log/thin.<port3>.log
nohup bundle exec sidekiq -q default -q mailers -L </absolute/path/to/evaluator/repo>/log/sidekiq.log -P </absolute/path/to/evaluator/repo>/tmp/pids/sidekiq.pid &
eof
~               
```


Hook config.json
```json
{
        "ah450/evaluator": {
                "secret": "<gh hook secret>",
                "pre_pull_script": "scripts/evaluator/pre_pull.sh",
                "pull_script": "scripts/evaluator/pull.sh",
                "post_pull_script": "scripts/evaluator/post_pull.sh",
                "ref": "refs/heads/master"
        }
}

```