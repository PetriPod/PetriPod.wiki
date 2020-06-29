This has been adapted from [this french writeup](https://www.grottedubarbu.fr/traefik-2-k3s/) and [the traefik documentation](https://docs.traefik.io/user-guides/crd-acme/), although that was organized nicely and very up to date so mostly this is just a translation.

Here is the [repository provided by the original author](https://github.com/lfache/K3S-stackfiles). You can also see an example of exposing the kubernetes dashboard here.

## Pre-requisite:
Install k3s, without traefik:
```
curl -sfL https://get.k3s.io | sh -s - --no-deploy=traefik
```
Check your install:
```
sudo kubectl get nodes
```
## Deploying Traefik 2
Deploying Traefik is a 3 step process:
* Declare CRD/roles
* Create a `traefik.yml` configmap
* Deploy and expose Traefik


### 1. Declare CRD and Roles

I will not elaborate here because it is a clean copy-paste from the [very well done official documentation](https://docs.traefik.io/user-guides/crd-acme/#ingressroute-definition).

### 2. ConfigMap: Traefik.yml

Here is an example `ConfigMap.yml`:
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: traefik-config-static
  namespace: default
  labels:
    app: traefik
data:
  traefik.yml: |
    entryPoints:
      web:
        address: :80
        http:
          redirections:
            entryPoint:
              to: websecure
              scheme: https

      websecure:
        address: :443
        http:
          tls:
            certResolver: myresolver

    api:
      insecure: true

    providers:
      kubernetesCRD: {}

    certificatesResolvers:
      myresolver:
        acme:
          caServer: https://acme-staging-v02.api.letsencrypt.org/directory
          email: "EMAIL"
          storage: "/letsencrypt/acme.json"
          tlsChallenge: {}
```

A new feature in version 2.2 is to direct traffic directly from HTTP to HTTPS. No need to create another endpoint and use a middleware with a specific rule for this:
```
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
```

Autre novelty is the ability to declare a `certResolver` on the endpoint. No need to do it systematically:

```
  websecure:
    address: :443
    http:
      tls:
        certResolver: myresolver
```

### 3. Traefik deployment

For this demonstration, I will declare a `Traefik` service as well as a `Whoami` service:
```
apiVersion: v1
kind: Service
metadata:
  name: traefik

spec:
  ports:
    - protocol: TCP
      name: web
      port: 80
    - protocol: TCP
      name: admin
      port: 8080
    - protocol: TCP
      name: websecure
      port: 443
  type: LoadBalancer
  selector:
    app: traefik

---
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
```
And the declaration of the deployment. Here you may change the path for letsencrypt folder if you desire:

```
spec:
  replicas: 1
  selector:
    matchLabels:
      app: traefik
  template:
    metadata:
      labels:
        app: traefik
    spec:
      serviceAccountName: traefik-ingress-controller
      containers:
        - name: traefik
          image: traefik:v2.2
          volumeMounts:
            - name: traefik-config-static
              mountPath: /etc/traefik/
            - name: letsencrypt
              mountPath: "/letsencrypt/"
      volumes:
        - name: traefik-config-static
          configMap:
            name: traefik-config-static
        - name: letsencrypt
          hostPath:
            path: /home/debian/stackfiles/traefik/letsencrypt
            type: Directory
```

And lastly, here is the `Ingress` route declaration. Here you **must** change your domain:

```
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRoute
metadata:
  name: ingressroutetls
  namespace: default
spec:
  entryPoints:
    - websecure
  routes:
  - match: Host(`my.domain.com`)
    kind: Rule
    services:
    - name: whoami
      port: 80
```

## Redis

Here we will also use redis to store data. Here is a `redis.yml`: **Keep in mind this is not secured***
```
apiVersion: v1
kind: Namespace
metadata:
  name: database
---
apiVersion: v1
kind: Service
metadata:
  name: redis-master
  labels:
    app: redis
  namespace: database
spec:
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  labels:
    app: redis
  namespace: database
spec:
  selector:
    matchLabels:
      app: redis
  replicas: 1
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:5-alpine
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
          ports:
            - containerPort: 6379
```

We are going to create a dedicated namespace for the database.

```
sudo kc apply -f redis.yml
```
I will save some values in the database

```
sudo kubectl get po -n database
```
I can connect to this with the redis-cli command so I can manually enter my values:

```
sudo kubecel exec -n database -it redis-6d54f486f8-65xkj -- redis-cli
```

And then we can set some values. Here I will use a middleware with security headers (not necessary just a demo)

```
set traefik/http/middlewares/SecHeaders/headers/frameDeny true
set traefik/http/middlewares/SecHeaders/headers/contentTypeNosniff true
set traefik/http/middlewares/SecHeaders/headers/browserXssFilter true
set traefik/http/middlewares/SecHeaders/headers/stsIncludeSubdomains true
set traefik/http/middlewares/SecHeaders/headers/stsSeconds 31536000
```

Now I am required to declare redis as a provider in traefik. We will add this to our configmap:

```
    providers:
      kubernetesCRD: {}

      redis:
        endpoints:
          - "redis-master.database.svc.cluster.local:6379"
```

And now I can use my middleware on the `websecure` entrypoint to set these headers automatically.
```
      websecure:
        address: :443
        http:
          tls:
            certResolver: myresolver
          middlewares:
          - SecHeader@redis
```

Using redis is just an example, and many other providers can be used. See [the official documentation](https://docs.traefik.io/providers/overview/#supported-providers) for a list of providers.

You can check all of this on the traefik dashboard, served on localhost:8080. We can also create a router to expose this on a domain.
