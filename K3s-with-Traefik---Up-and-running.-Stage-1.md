# Notes

This method usese the out-of-the-box installation with Traefik and servicelb.

# Update Debian

    su -
    apt install curl sudo
    addgroup <user> sudo


# Install k3s on server
Follow guide: [K3S Quick Start](https://rancher.com/docs/k3s/latest/en/quick-start/)

    export K3S_KUBECONFIG_MODE="644"
    curl -sfL https://get.k3s.io | sh -s - --no-deploy=traefik

Check status:

    systemctl status k3s
    kubectl get service --all-namespaces
    sudo kubectl get nodes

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


## Add stable repo from Helm

    helm repo add stable https://kubernetes-charts.storage.googleapis.com/

Test the connection

    curl http://<EXTERNAL-IP>

You should get a 404 not found because no services are connected yet.

# Configure Traefik for enabling the dashboard
Edit the file on the server

        nano /var/lib/rancher/k3s/server/manifests/traefik.yaml

Add dashboard lines:

```

kind: HelmChart
metadata:
  name: traefik
  namespace: kube-system
spec:
  chart: https://%{KUBERNETES_API}%/static/charts/traefik-1.81.0.tgz
  valuesContent: |-
    rbac:
      enabled: true
    ssl:
      enabled: true
    metrics:
      prometheus:
        enabled: true
    # From here:
    dashboard:
        enabled: true
        domain: "traefik.<your_domain>"
    # To here ^^^
    kubernetes:
      ingressEndpoint:
        useDefaultPublishedService: true
    image: "rancher/library-traefik"
    tolerations:
      - key: "CriticalAddonsOnly"
        operator: "Exists"
      - key: "node-role.kubernetes.io/master"
        operator: "Exists"
        effect: "NoSchedule"
```

## Test that the dashboard works
On the client PC run

    kubectl -n kube-system port-forward service/traefik-dashboard 8080:80

Then browse to [http:://localhost:8080](http:://localhost:8080) . You should see the dashboard.

