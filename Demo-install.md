This summarizes one of the proposals in Environments WG on how to provide easy installation 
for demo with the new installer. The demo installer assumes a clean cluster, without Istio
installed. Upgrading from previous demo installers is not supported. 

A user who wants to use an istio similar with 1.1 demo will only need to type:

```
  kubectl -k github.com/istio/installer/test/demo
```

To uninstall:

```
  kubectl delete all -n istio-system -l istio-profile=demo
  kubectl delete ValidatingWebhookConfiguration  istio-galley
  kubectl delete MutatingWebhookConfiguration istio-sidecar-injector-istio-system
  kubectl delete ns istio-system
```

The uninstall will not remove the CRDs. To also delete the CRDs - which will delete any user config
using the CRDs:

```
    kubectl delete crds -l istio-profile=demo
```


## TODO
- demo with separate namespace (citadel still needs to be in istio-system)
- fix citadel to allow it to include/exclude namespaces
- check how much customization can be done to the demo