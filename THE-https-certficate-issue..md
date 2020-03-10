## The beginning of the end

<img src="https://mk0wpwhitesec1it7616.kinstacdn.com/wp-content/uploads/2019/09/https_certificate_browser_featured.png" alt="drawing" width="400"/>

To issue our TLS certificate, we were using [kube-lego](https://github.com/jetstack/kube-lego) which basically is a software (docker container in our case) that requests certificates for Kubernetes Ingress resources from Let's Encrypt. In the end of Novemeber, due to our cloud infrastructure maintenance, we had to reboot our Neurolibre instance(s). But beggining from November, they stopped issuing new certificates!

## Migrating to cert-manager
Of course, the first thing we wanted to do is migrating from kube-lego to cert-manager (their new project) using the [official documentation](https://cert-manager.io/docs/tutorials/acme/migrating-from-kube-lego/).

<img src="https://github.com/jetstack/cert-manager/blob/master/logo/logo.png" alt="drawing" width="150"/>

But because we lost our instance (remember we had to rebuild them), we could not take back our previous certificate. Even if we had them we would still need to renew them threw cert-manager, so we needed to understand how to make it work to have full control over our installation from bare-metal with reproducible code (using [terraform](https://www.terraform.io/)).

## Bare-metal considerations
Hopefully, binderhub provide a good documentation (even if the project is still in beta), specifically on [how to setup https](https://binderhub.readthedocs.io/en/latest/https.html).
Recently we had big issues with our TLS certificate renewal, 

https://binderhub.readthedocs.io/en/latest/setup-binderhub.html