
Don't forget to replace content of angle brackets

```
[Unit]
Description=Evaluator thin instances
After=network.target sidekiq.service
Requires=sidekiq.service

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
After=network.target redis.service
Requires=redis.serive

[Service]
WorkingDirectory=<working directory>
ExecStart=<path/to/rbenv>/shims/bundle exec sidekiq start -C evaluator.yml
User=<user>
Group=<group>




[Install]
WantedBy=default.target
```
