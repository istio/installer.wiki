This summarizes one of the proposals in Environments WG on how to provide easy installation 
for demo with the new installer.

# The easy option - no pre-existing Istio

The easy installation assumes a clean cluster, without Istio installed. Upgrading from previous demo installers is not supported, nor upgrading to a full Istio without removing the demo installer. 

A user who wants to use an istio similar with 1.1 demo will only need to type:

```
  kubectl apply -k github.com/istio/installer/crds
  kubectl apply -k github.com/istio/installer/test/demo
```

To uninstall:

```
  kubectl delete ns istio-system
  kubectl delete ValidatingWebhookConfiguration  istio-galley
  kubectl delete MutatingWebhookConfiguration istio-sidecar-injector-istio-system
  kubectl delete crds -l istio-profile=demo
```

