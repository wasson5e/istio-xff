# Istio XFF

I need to test and see if I can forward IP addresses from outside the cluster into pods inside so that ip address whitelists can be used in the nginx pods.

## Istio Installation
1) Install using HELM charts

```
helm install istio-base istio/base -n istio-system --set defaultRevision=default --create-namespace
helm install istiod istio/istiod -n istio-system --wait
```


## Working
### Changes needed
1) Update the istio-ingress service in the istio-ingress namespace to set the traffic policy to local

`kubectl patch svc <service-name> -n <namespace> -p '{"spec":{"externalTrafficPolicy":"Local"}}'`

2) Rebuild the UI pods to have the http_realip_module

`./configure ..... --with-http_realip_module`

3) Update the configmap with the following

```
server {
    #XFF Information
    set_real_ip_from 192.168.1.1; #this is where the XFF should source from, update it
    real_ip_header X-Forwarded-For;
    real_ip_recursive on;
    location /<api> {
        satisfy any;
        allow <the ip that you want>;
        deny all;
        #otherstuff
    }
}
```

Need to do test containers to get the correct information from the system before pushing it fully to the containers.