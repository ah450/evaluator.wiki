
Don't forget to replace content of angle brackets

```
[Unit]
Description=Evaluator thin instances
After=network.target sidekiq.service redis.service postgresql.service
Requires=sidekiq.service redis.service postgresql.service

[Service]
WorkingDirectory=<working directory>
ExecStart=<path/to/rbenv>/shims/bundle exec thin start -C evaluator.yml
Type=forking
User=<user>
Group=<group>




[Install]
WantedBy=default.target

```


```
[Unit]
Description=Evaluator sidekiq instances
After=network.target redis.service postgresql.service
Requires=redis.service postgresql.service

[Service]
WorkingDirectory=<working directory>
ExecStart=<path/to/rbenv>/shims/bundle exec sidekiq -q mailers -q default -L sidekiq.log
User=<user>
Group=<group>




[Install]
WantedBy=default.target
```
