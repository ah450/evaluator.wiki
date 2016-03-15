Content of evaluator.yml (used by evaluator systemd service)
```yml
---
chdir: "</absolute/path/to/evaluator/repo>"
environment: production
address: 0.0.0.0
port: <start port>
timeout: 30
log: "</absolute/path/to/evaluator/repo>/log/thin.log"
pid: tmp/pids/thin.pid
max_conns: 1024
max_persistent_conns: 100
require: []
wait: 30
threadpool_size: 20
servers: 4
daemonize: true

```
