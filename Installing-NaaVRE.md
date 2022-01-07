# Helm 

## Prerequisites  

### k8s cluster 
```shell
kubectl version
```
Output:
```shell
Client Version: version.Info{Major:"1", Minor:"23", GitVersion:"v1.23.1", GitCommit:"86ec240af8cbd1b60bcc4c03c20da9b98005b92e", GitTreeState:"clean", BuildDate:"2021-12-16T11:41:01Z", GoVersion:"go1.17.5", Compiler:"gc", Platform:"linux/amd64"}
Server Version: version.Info{Major:"1", Minor:"21", GitVersion:"v1.21.2", GitCommit:"092fbfbf53427de67cac1e9fa54aaa09a28371d7", GitTreeState:"clean", BuildDate:"2021-06-16T12:53:14Z", GoVersion:"go1.16.5", Compiler:"gc", Platform:"linux/amd64"}
WARNING: version difference between client (1.23) and server (1.21) exceeds the supported minor version skew of +/-1
```

### Helm
```shell
helm version
```
Output:
```shell
version.BuildInfo{Version:"v3.7.0", GitCommit:"eeac83883cb4014fe60267ec6373570374ce770b", GitTreeState:"clean", GoVersion:"go1.16.8"}
```

### Ingress
The installation is tased with this ingress controller: https://artifacthub.io/packages/helm/okteto/nginx-ingress

### Persistent Volumes
The installation is tased with this persistent volume provisioner: https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/

## Helm Charts

###
