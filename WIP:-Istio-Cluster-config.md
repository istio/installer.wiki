An Istio installation consists of several group of components, with different scope and 
required permissions. The new install is separating the 'cluster-wide'/'cluster-admin' 
components from 'namespace' scoped components that can be deployed without cluster-admin
credentials. It is expected that the namespace-scoped components may be managed by a CI/CD
or automated tools, and we want to allow minimally scoped credentials to be used. 

For a long time we had 2 step install process - the first step installing CRDs ( istio-init ),
and then the second step installing the components mixed with related cluster-wide resources.

We are now providing an option for the first step to include all cluster-wide configs - CRDs,
cluster roles, cluster role bindings, required namespaces and service accounts. The later are
needed in order to be able to create cluster role bindings. 

Installation of cluster wide resources should be the first step, replacing the crd install:

```
kubectl apply -k github.com/istio/installer/kustomize/cluster --prune -l istio=cluster
``` 


## Future changes 

- require that cluster-wide resources remain stable across a TLS cycle, so the 'admin-creds'
step can be done manually - including review of the permissions and cluster-wide resources.  

