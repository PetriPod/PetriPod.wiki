# Notes

This method leaves out the built-in traefik and loadbalancer, and uses metallb and ngins instead.
It follows [this guide](https://medium.com/containerum/how-to-launch-nginx-ingress-and-cert-manager-in-kubernetes-55b182a80c8f) but uses updated versions where available.

# Update Debian

    su -
    apt install curl sudo
    addgroup <user> sudo


# k3s with metallb and nginx as ingress controller

    export K3S_KUBECONFIG_MODE="644"
    export INSTALL_K3S_EXEC=" --no-deploy servicelb --no-deploy traefik"
    curl -sfL https://get.k3s.io | sh -

Check status:

    systemctl status k3s
    kubectl get service --all-namespaces

Look for the --no-deploy and that services are up.

## Install kubectl (client PC)
[Install Kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

    curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
    chmod +x ./kubectl
    # Can be skipped if you do not wat it in system PATH:
    sudo mv ./kubectl /ust/local/bin

## Allow kubectl from client PC

    scp kpo@10.0.0.31:/etc/rancher/k3s/k3s.yaml ~/.kube/config
    sed -i 's/127\.0\.0\.1/<your>\.<ip>\.<address>\.<here>/g' ~/.kube/config

Test connection

    kubectl get pods --all-namespaces

## Install Helm 3, the package manager (client PC)
[Helm](https://helm.sh/docs/) can be installed through a package manager or just as a binary, like kubectl.  See [Helm Releases](https://github.com/helm/helm/releases).
Here we get the binary, like kubectl.  Perform these steps on the client PC.

    curl https://get.helm.sh/helm-v3.2.4-linux-amd64.tar.gz | tar zxvf -
    # Move to a place on PATH (can be skipped)
    sudo mv linux-amd64/helm /usr/local/bin/helm


## Add stable repo from Helm

    helm repo add stable https://kubernetes-charts.storage.googleapis.com/

## Install metallb a bare metal loadbalancer

    helm install metallb stable/metallb --namespace kube-system \
      --set configInline.address-pools[0].name=default \
      --set configInline.address-pools[0].protocol=layer2 \
      --set configInline.address-pools[0].addresses[0]=10.0.0.90-10.0.0.99

The IP range is the one where load balancer listeners will listen.  It is a range on your LAN which you can steer your Internet router towards eventually.

Watch it deploy:

    kubectl get pods -n kube-system -l app=metallb -o wide -w

## Install nginx as ingress controller

    helm install nginx-ingress stable/nginx-ingress --namespace kube-system \
        --set controller.image.repository=quay.io/kubernetes-ingress-controller/nginx-ingress-controller-`dpkg --print-architecture` \
        --set controller.image.tag=0.32.0 \
        --set controller.image.runAsUser=101 \
        --set defaultBackend.enabled=false

Watch it deploy:

    kubectl get pods -n kube-system -l app=nginx-ingress -o wide -w

See which loadbalancer it is connected to:

    kubectl get services  -n kube-system -l app=nginx-ingress -o wide

Test the connection

    curl http://<EXTERNAL-IP>

You should get a 404 not found because no services are connected yet.

## Install cert-manager
[https://hub.helm.sh/charts/jetstack/cert-manager]

    helm repo add jetstack https://charts.jetstack.io
    helm repo update
    kubectl apply --validate=false -f https://github.com/jetstack/cert-manager/releases/download/v0.15.1/cert-manager.crds.yaml
    helm install cert-manager jetstack/cert-manager --namespace kube-system

Watch it

    kubectl get pods -n kube-system -A -o wide -w

## Add LetsEncrypt
LetsEncrypt gives SSL option with certificates issues by LetsEncrypt.

### Use this for staging - test purposes
    cat <<EOF | kubectl apply -f -
    apiVersion: cert-manager.io/v1alpha2
    kind: ClusterIssuer
    metadata:
      name: letsencrypt-staging
    spec:
      acme:
        email: <EMAIL>
        server: https://acme-staging-v02.api.letsencrypt.org/directory
        privateKeySecretRef:
          name: letsencrypt-staging
        solvers:
        - http01:
            ingress:
              class: nginx
    EOF

### Use this for production - non-test purposes

    cat <<EOF | kubectl apply -f -
    apiVersion: cert-manager.io/v1alpha2
    kind: ClusterIssuer
    metadata:
      name: letsencrypt-prod
    spec:
      acme:
        email: <EMAIL>
        server: https://acme-v02.api.letsencrypt.org/directory
        privateKeySecretRef:
          name: letsencrypt-prod
        solvers:
        - http01:
            ingress:
              class: nginx
    EOF

# Examples

## Example configuration of Ingress with SSL

    ---
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      name: my-ingress
      annotations:
        kubernetes.io/ingress.class: "nginx"
        cert-manager.io/cluster-issuer: "letsencrypt-staging"
    spec:
      tls:
      - hosts:
        - <domain>
        secretName: "<domain>-staging-tls"
      rules:
      - host: <domain>
        http:
          paths:
            - path: /
              backend:
                serviceName: <service_name>
                servicePort: 80
    ---

## Example persistent volume configuration

First add a definition of the volume, path and size. Add file example.nfs.persistentvolume.yaml:

    # example.nfs.persistentvolume.yaml
    ---
    apiVersion: v1
    kind: PersistentVolume
    metadata:
      name: example-ssd-volume
      labels:
        type: local
    spec:
      storageClassName: manual
      capacity:
        storage: 1Gi
      accessModes:
        - ReadWriteOnce
      hostPath:
        path: "/mnt/ssd/example"
    ---

Apply the configuration:

    kubectl apply -f example.nfs.persistentvolume.yaml

To apply the claim for a volume do like this. Add file example.bfs.persistentvolumechaim.yaml

    # example.nfs.persistentvolumeclaim.yml
    ---
      apiVersion: v1
      kind: PersistentVolumeClaim
      metadata:
        name: example-ssd-volume
      spec:
        storageClassName: manual
        accessModes:
          - ReadWriteOnce
        resources:
      requests:
            storage: 1Gi
    ---

    kubectl apply -f example.nfs.persistentvolumeclaim.yaml

[Kubernetes PersistentVolumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/}

# Other useful information

## Useful commands

    kubectl -n <service> logs -f $(kubectl -n <service> get pod -o name)
    kubectl -n <service> decribe $(kubectl -n <service> get pod -o name)


## Helm Commands
[https://helm.sh/docs/intro/quickstart/#initialize-a-helm-chart-repository]

Search the repo

        helm search repo stable

Update the repo

        helm repo update

Install a pod

        helm install stable/hackmd --generate-name

Get information

        helm show chart stable/hackmd

or

        helm show all stable/hackmd

Removing a pod

        helm uninstall hackmd

## Watching deployment status
It takes a while to deploy a container, just like docker pull.  Watch the progress like this

        kubectl get pods -w

When it says "Running" you are good to go.

## Initial contact
Follow the instauction emitted by Helm.  This will not create a link to Traefik, just a temporary port forward to the new service.

        kubectl port-forward hackmd-1593264092-7984f4cfd6-4q9r6 8080:3000

Note the help text for this particular Helm Chart is wrong on the listening port of that container.
This was found by issuing a `kubectl logs <pod nmae>` and looking at the logfile.

## Securing Helm
Skipped for now:
[https://v2.helm.sh/docs/using_helm/#understand-your-security-context]

# Add the Petri Helm Chart Repo
TODO [https://helm.sh/docs/howto/chart_repository_sync_example/]


# Links
LetsEncrypt Clusterissuer and more:
https://medium.com/containerum/how-to-launch-nginx-ingress-and-cert-manager-in-kubernetes-55b182a80c8f