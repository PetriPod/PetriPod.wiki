# Deploy k3s via ansible

> requires password-less ssh authentication from the client to the server.

1. Edit inventory/petridsih/hosts.ini
2. Edit inventory/petridish/all.yml - edit the username
2. run `ansible-playbook ansible/site.yml -i ansible/inventory/my-cluster/hosts.ini`


# Quickly up and running (manual way, but to get the process tried)
