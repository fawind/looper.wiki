## Test Runner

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

* Pass env variables cmds
* Wait for container e.g. using `HEALTHCHECKS`
* Only start single SUT container for replay modus