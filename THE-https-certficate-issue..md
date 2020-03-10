To issue our TLS certificate, we were using [kube-lego](https://github.com/jetstack/kube-lego) which basically is a software (docker container in our case) that requests certificates for Kubernetes Ingress resources from Let's Encrypt. In the end of Novemeber, due to our cloud infrastructure maintenance, we had to reboot our Neurolibre instance(s). But beggining from November, they stopped issuing new certificate!

Recently we had big issues with our TLS certificate renewal, 

https://binderhub.readthedocs.io/en/latest/setup-binderhub.html