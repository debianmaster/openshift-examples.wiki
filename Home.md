Welcome to the openshift-examples wiki!

`` source example-mysqlscript.sql`` will load script into mysql

>  Remove sticky sessions
```sh
oc annotate route helloworld --overwrite haproxy.router.openshift.io/balance=roundrobin
```
 
