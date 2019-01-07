## Test Runner [outdated]

```
# dockertest.yml
# dockerTest --config dockerTest.yml [record|replay]

service: <docker service name to test>
test: <shell command to execute test>
overrides:
 - <docker service name to override>: <docker image with override>

mitmPort: 9090
```

## Open Tasks

* Pass env variables to cmds
* Wait for container e.g. using `HEALTHCHECKS`
* Only start single SUT container for replay
* How to handle stateful request?
  * Add unique url param? `/my-url?replayId=123`
    * How to guarantee consistent ordering? Replay id has to deterministic?
* Blackbox mock services