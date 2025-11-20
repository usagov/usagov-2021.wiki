In order to compile the Analytics Reporter locally (for example, if you need to run npm to upgrade packages):

```
docker build --force-rm -t gsatts/usagov-2021:reporter-daleTest123 -f .docker/Dockerfile-reporter .
docker run -d --name reporter-container --rm gsatts/usagov-2021:reporter-daleTest123
docker exec -it reporter-container bash
```
...  and then when inside there `cd /analytics-reporter/`  

Note that these instructions don't get you a fully-functional setup; it's not going to be connected to Google Analytics nor did we tell it where to store output. If you take that on, please update this page! 