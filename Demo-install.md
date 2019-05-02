This summarizes one of the proposals in Environments WG on how to provide easy installation 
for demo with the new installer. 

A user who wants to use an istio similar with 1.1 demo will only need to type:

```
  kubectl -k github.com/istio/installer/test/demo
```

To uninstall:

```
  kubectl delete all -n istio-system -l istio-profile=demo
```

The uninstall will not remove the CRDs.

## TODO
- demo with separate namespace (citadel still needs to be in istio-system)
- fix citadel to allow it to include/exclude namespaces
- check how much customization can be done to the demo