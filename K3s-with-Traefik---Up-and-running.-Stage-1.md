# Introduction

This method installs K3S without Traefik 1.x and we deploy Traefik 2 AND KlipperLB on top.
The source of this recipe comes from this [excellent person from Switzerland](https://www.cellerich.ch/2020/02/16/use-traefik-2-x-with-automatic-lets-encrypt-with-your-k3s-cluster-on-civo/).  Reading this article cleared up many hours of frustration for achieving the wanted result: Traefik 2 + Dashboard over https.  What I discovered is the the load balancer is _also_ no installed when Traefik is omitted fromt eh basic installation.

We use two machines: "Server", and "Client".  The headings below signal where the commands are applied from.

The outcome of this first stage is a K3S system with Traefik 2.2, KlipperLB loadbalancer, http and https pulled through, and access to the Traefik dashboard behind BasicAuth.  TLS for LetsEncrypt is also setup, but at the time of writing I was not able to verify as my limit was reached on both staging and production certificates :-)

Let's go!:

# Server: Update Debian (if you are on Debian)

    su -
    apt install curl sudo
    addgroup <user> sudo

# Server: Install k3s
Follow guide: [K3S Quick Start](https://rancher.com/docs/k3s/latest/en/quick-start/)

    export K3S_KUBECONFIG_MODE="644"
    curl -sfL https://get.k3s.io | sh -s - --no-deploy=traefik

Check status:

    systemctl status k3s
    kubectl get service --all-namespaces
    sudo kubectl get nodes

## Client: Install kubectl
[Install Kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

    curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
    chmod +x ./kubectl
    # Can be skipped if you do not wat it in system PATH:
    sudo mv ./kubectl /ust/local/bin

## Setup Bash completion
(From [Kubernetes cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
This will make your life easier!

    source <(kubectl completion bash) # setup autocomplete in bash into the current shell, bash-completion package should be installed first.
    echo "source <(kubectl completion bash)" >> ~/.bashrc # add autocomplete permanently to your bash shell.

## Setup a shorthand alias for kubectl
This will also make your life easier.

    alias kc=kubectl
    complete -F __start_kubectl kc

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
