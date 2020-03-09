CGRateS can be run via docker using the custom registry. There are two ways it can be called:

## 1.Directly from docker:
 - cgr-engine:
```
docker run --rm -itv `pwd`:/etc/cgrates -p 2080:2080 -p 2012:2012 --name cgr-engine --restart always dkr.cgrates.org/nightly/cgr-engine /cgr-engine --logger=*stdout -httprof_path=/pprof
```
 - cgr-console
```
docker run --rm -it --name cgr-console dkr.cgrates.org/nightly/cgr-console /cgr-console -server=cgr-engine:2012
```
 - cgr-loader
```
docker run --rm -it -v ../../conf/samples/docker/:/etc/cgrates/:ro -v ../../tariffplans/tutorial/:/data/:ro --name cgr-loader dkr.cgrates.org/nightly/cgr-loader /cgr-loader -config_path=/etc/cgrates/ -path=/data/ -caches_address="conn1" -scheduler_address="conn1" -verbose
```
 - cgr-migrator
```
docker run --rm -itv ../../conf/samples/docker/:/etc/cgrates/:ro --name cgr-migrator dkr.cgrates.org/nightly/cgr-migrator /cgr-migrator -config_path=/etc/cgrates/ --exec=*set_versions
```

## 2.Using docker-compose
