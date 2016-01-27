```
[Unit]
Description=Evaluator thin instances
After=network.target

[Service]
WorkingDirectory=<working directory>
ExecStart=<path/to/rbenv>/shims/bundle exec thin start -C evaluator.yml
Type=forking
User=<user>
Group=<group>




[Install]
WantedBy=default.target

```

Don't forget to replace content of angle brackets