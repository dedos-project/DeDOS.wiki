# DeDOS
To start the runtime with the webserver application, execute
```shell
./global_controller -j dfg/webserver/webserver_1rt.json
```
and
```shell
./rt -j dfg/webserver/webserver_1rt.json -i 1
```

Then visit `https://localhost:8081` from a web browser

## Install documentation
* [Dependencies](dependent-libraries)
* [Database Configuration](database-configuration)

## For information on writing MSUs, view:
* [Writing MSUs](Writing-msus)
* [MSU receive function](Msu-receive-function)
* [Logging](Logging)
* [Testing](Testing)
