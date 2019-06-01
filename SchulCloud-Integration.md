# Setup
Used the docker instructions based on [this guide](https://docs.schul-cloud.org/display/SCDOK/Setup#Setup-Variante2:Windows10mitDocker(veraltet,Aktualisierungtbd)):

```
git clone -b 434-docker-for-local-development https://github.com/schul-cloud/schulcloud-server 
```

**Test Command:**
```bash
docker-test record --service schulcloud-server --test '(cd schulcloud-client && node_modules/.bin/mocha test/login)' --sleep 10000
```