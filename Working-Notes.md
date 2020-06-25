# Deploy k3s via ansible

> requires password-less ssh authentication from the client to the server.

1. Edit inventory/petridsih/hosts.ini
2. Edit inventory/petridish/all.yml - edit the username
2. run `ansible-playbook ansible/site.yml -i ansible/inventory/my-cluster/hosts.ini`


# Quickly up and running (manual way, but to get the process tried)
```
# Install K3S
curl -sfL https://get.k3s.io | sh -

# Install local file storage provider
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
kubectl get storageclass

# Get Arkade - a package installer
curl -sLS https://dl.get-arkade.dev | sudo sh

# Install Portainer (Beta) with Kubernetes support
arkade install portainer
```

## Helm Charts
```
# Get Helm
curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get > install-helm.sh
chmod u+x install-helm.sh
./install-helm.sh

# Setup service account
kubectl -n kube-system create serviceaccount tiller
kubectl create clusterrolebinding tiller --clusterrole cluster-admin --serviceaccount=kube-system:tiller

# Make sure we don't get a "dial :8080 failure"
kubectl config view --raw > ~/.kube/config

# Initialize
helm init --service-account tiller

# Search for a package
helm search mysql
```

## See running pods (in namespace)
```
kubectl get pods
kubectl -n kube-system get pods
```

## Kubernetes dashboard
```
kubectl create -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.3/aio/deploy/recommended.yaml
```
The 'fun' bit here is that it needs a proxy `kubectl proxy`, and this only accepts localhost connections.
kubectl must be installed on the client computer.  The proxy can be run on the K3S node as well, but not attempted.

## Links used
- https://www.portainer.io/2020/04/portainer-for-kubernetes-in-less-than-60-seconds/
- https://stackoverflow.com/questions/45914420/why-tiller-connect-to-localhost-8080-for-kubernetes-api
- https://medium.com/@marcovillarreal_40011/cheap-and-local-kubernetes-playground-with-k3s-helm-5a0e2a110de9
- https://github.com/kubernetes/dashboard
- https://www.replex.io/blog/how-to-install-access-and-add-heapster-metrics-to-the-kubernetes-dashboard
- https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/