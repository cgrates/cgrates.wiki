CGRateS can be run via docker using the custom registry. There are two ways it can be called:

## 1.Directly from docker:
 - cgr-engine:
```
docker run -v `pwd`:/etc/cgrates -p 2080:2080 -p 2012:2012 --name cgr-engine --restart always dkr.cgrates.org/nightly/cgr-engine
```
 - cgr-console
```
docker run -it --name cgr-console dkr.cgrates.org/nightly/cgr-console -server=cgr-engine:2012
```
 - cgr-loader
```
docker run -v ../../conf/samples/docker/:/etc/cgrates/:ro -v ../../tariffplans/tutorial/:/data/:ro --name cgr-loader dkr.cgrates.org/nightly/cgr-loader -path=/data/ -caches_address="conn1" -scheduler_address="conn1" -verbose
```
 - cgr-migrator
```
docker run -v ../../conf/samples/docker/:/etc/cgrates/:ro --name cgr-migrator dkr.cgrates.org/nightly/cgr-migrator --exec=*set_versions
```

## 2.Using docker-compose
All example of docker-compose can be found [here](https://github.com/Trial97/cgrates/tree/master/data/docker/scratch).
The example can be run using the following commands:
 - cgr-engine:
```
docker-compose -f cgr-engine.yaml up
```

For the first time after starting the cgr-engine it is needed to run the `cgr-migrator` with `-exec=*set_versions` using:
 - cgr-migrator
```
docker-compose -f cgr-migrator.yaml up
```
 - cgr-console
```
docker-compose -f cgr-console.yaml run --rm cgr-console
```
 - cgr-loader
```
docker-compose -f cgr-loader.yaml up
```
