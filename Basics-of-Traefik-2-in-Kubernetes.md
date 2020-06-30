**I haven't tested this enough to make sure it 100% works, this is more of a working document atm**

This was originally adapted from [this french writeup](https://www.grottedubarbu.fr/traefik-2-k3s/) but now that I know more I have redone most of it. Now much more of it is derived from [the official traefik documentation](https://docs.traefik.io/user-guides/crd-acme/).

Here is the [repository provided by the original author](https://github.com/lfache/K3S-stackfiles). You can also see an example of exposing the kubernetes dashboard here.

# Pre-requisite:
## Install k3s, without traefik:
```
curl -sfL https://get.k3s.io | sh -s - --no-deploy=traefik
```
Check up on your install with:
```
sudo kubectl get pods --all-namespaces
```
Ensure that there is no traefik-* pod running.
## Install kubectl (client PC)
[Install Kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

    curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
    chmod +x ./kubectl
    # Can be skipped if you do not wat it in system PATH:
    sudo mv ./kubectl /ust/local/bin

## Allow kubectl from client PC

    scp <user>@<hostip>:/etc/rancher/k3s/k3s.yaml ~/.kube/config
    sed -i 's/127\.0\.0\.1/<your>\.<ip>\.<address>\.<here>/g' ~/.kube/config

Test connection

    kubectl get pods --all-namespaces

## Install Helm 3, the package manager (client PC)
[Helm](https://helm.sh/docs/) can be installed through a package manager or just as a binary, like kubectl.  See [Helm Releases](https://github.com/helm/helm/releases).
Here we get the binary, like kubectl.  Perform these steps on the client PC.

    curl https://get.helm.sh/helm-v3.2.4-linux-amd64.tar.gz | tar zxvf -
    # Move to a place on PATH (can be skipped)
    sudo mv linux-amd64/helm /usr/local/bin/helm


## Add stable repo from Helm (client pc)

    helm repo add stable https://kubernetes-charts.storage.googleapis.com/

## Add the Traefik repo

    helm repo add traefik https://containous.github.io/traefik-helm-chart

# Installing Traefik

First we need to update the Helm's repositorys:
```
helm repo update
```

Before installing, we can configure our installation by modifying the values.yaml file. [Here is the default valuse.yaml](https://raw.githubusercontent.com/containous/traefik-helm-chart/master/traefik/values.yaml).

Once we have configured our deployment, we can deploy:
```
helm install --values=./traefik-values.yaml --namespace=kube-system traefik traefik/traefik
```

To specify addiditonal configuration for traefik itself, we can use a values.yaml:

    helm install --values=./traefik-values.yaml --namespace=kube-system traefik traefik/traefik

or we can pass arguments directly to the helm CLI:

    helm install --namespace=kube-system --set="additionalArguments={--log.level=DEBUG}" traefik traefik/traefik

Now Traefik has been installed. You should get a 404 by going to any domain or ip that points to your server (on port 80 and 443).

We can test functionality by typing:

```
curl http://10.0.1.5
```
This should return a 404.

## Exposing Services
### Traefik Dashboard
Now that we have traeifk installed, we can start to expose services. Let's start with the traefik dashboard itself. Here is an example:
```
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRoute
metadata:
  name: traefik-dashboard
spec:
  entryPoints:
    - web
  routes:
    - match: Host(`traefik.evan.im`) && (PathPrefix(`/dashboard`) || PathPrefix(`/api`))
      kind: Rule
      services:
        - name: api@internal
          kind: TraefikService
```

In this file, we:
* Define a new IngressRoute
* Tell traefik to only route requests to our dashboard if:
    * It is an HTTP request
    * the domain is "traefik.evan.im"
    * the path is /dashboard, or /api
* Tell traefik to route requests that match this criteria to api@internal, or the dashboard.

### Kubernetes dashboard
Here is an example of routing a service that is not part of traefik itself. For this example we will route HTTPS requests to k3s.evan.im to our kubernetes dashboard. Note here that we are only serving to https requests because of the entrypoint "websecure". Not the port:443 at the bottom. That is telling Traefik what port to find the kubernetes dashboard on locally.

```
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRouteTCP
metadata:
  name: kubernetes-dashboard
spec:
  entryPoints:
    - websecure
  routes:
  - match: Host(`k3s.evan.im`)
    services:
    - name: kubernetes-dashboard
      port: 443 
```

### A basic service
Here we will deploy the whoami service with two replicas and route it to ip.evan.im.

```
apiVersion: v1
kind: Service
metadata:
  name: whoami
spec:
  ports:
    - protocol: TCP
      name: web
      port: 80
  selector:
    app: whoami

---
kind: Deployment
apiVersion: apps/v1
metadata:
  namespace: default
  name: whoami
  labels:
    app: whoami

spec:
  replicas: 2
  selector:
    matchLabels:
      app: whoami
  template:
    metadata:
      labels:
        app: whoami
    spec:
      containers:
        - name: whoami
          image: containous/whoami
          ports:
            - name: web
              containerPort: 80

---
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRoute
metadata:
  name: ingressroutetls
  namespace: default
spec:
  entryPoints:
    - web
    - websecure
  routes:
  - match: Host(`your.example.com`) && PathPrefix(`/tls`)
    kind: Rule
    services:
    - name: whoami
      port: 80
```

# TLS
Up to this point, even though we have exposed services to https ports, we have not issued a certificate. This will cause the default traefik certificate to be used.