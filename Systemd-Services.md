
Don't forget to replace content of angle brackets

```
[Unit]
Description=Evaluator thin instances
After=network.target redis.service postgresql.service
Requires=redis.service postgresql.service

[Service]
Environment=IS_SERVER=true
WorkingDirectory=<working directory>
ExecStart=</path/to/rbenv>/shims/bundle exec thin start -C evaluator.yml
Type=forking
User=<user>
Group=<group>




[Install]
WantedBy=default.target

```