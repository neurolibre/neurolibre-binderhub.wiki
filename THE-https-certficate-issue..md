## The beginning of the end

<img src="https://mk0wpwhitesec1it7616.kinstacdn.com/wp-content/uploads/2019/09/https_certificate_browser_featured.png" alt="drawing" width="400"/>

To issue our TLS certificate, we were using [kube-lego](https://github.com/jetstack/kube-lego) which basically is a software (docker container in our case) that requests certificates for Kubernetes Ingress resources from Let's Encrypt. In the end of Novemeber, due to our cloud infrastructure maintenance, we had to reboot our Neurolibre instance(s). But beggining from November, they stopped issuing new certificates!

## Migrating to cert-manager
Of course, the first thing we wanted to do is migrating from kube-lego to the new [cert-manager](https://cert-manager.io/) using the [official documentation](https://cert-manager.io/docs/tutorials/acme/migrating-from-kube-lego/).

<img src="https://github.com/jetstack/cert-manager/blob/master/logo/logo.png" alt="drawing" width="150"/>

But because we lost our instance (remember we had to rebuild them), we could not take back our previous certificate. Even if we had them we would still need to renew them threw cert-manager, so we needed to understand how to make it work to have full control over our installation from bare-metal with reproducible code (using [terraform](https://www.terraform.io/)).

## Bare-metal considerations

<img src="https://content.spiceworksstatic.com/service.community/p/post_images/0000262107/597b76e9/attached_image/cc0c583f162391a1a51195f11fee810a.jpg" alt="drawing" width="500" align="middle"/>

Hopefully, binderhub provide a good documentation (even if the project is still in beta), specifically on [how to setup https](https://binderhub.readthedocs.io/en/latest/https.html). But they are working in a "user-friendly" environment (google cloud), with fast access to docker.io, load balance aaS which is not the case with our cloud provider (clean and old openstack installation).

*Why using https then, just stay on http?* 

No. First, we had some conflicts when trying to make it work publicy with our custom docker registry (maybe related to [this issue](https://github.com/jupyterhub/binderhub/issues/992)), but this should be feasible with docker.io. Second, we cannot guarantee a good security layer if the connection to the end-user is not encrypted! So we needed to stick to https.

## How we did it

<img src="https://image.shutterstock.com/z/stock-vector-boom-head-exploded-light-bulb-from-the-stress-at-work-pop-art-retro-vector-illustration-648645811.jpg" alt="drawing" width="300" align="middle"/>

After lot of headaches, huge amount of try/retry and exploding my head on the keyboard (you can have history [there](https://github.com/neurolibre/neurolibre-binderhub/issues/21)), I finally came up with a solution that you can find [there](https://github.com/neurolibre/terraform-binderhub/tree/master/terraform-modules/binderhub/assets).
Here is a wrap-up list of the major issues that we had, and that could be useful for you :
1. [Limit rates](https://letsencrypt.org/docs/rate-limits/). Let's encrypt wants to ensure fair usage by as many people as possible, so they limit the issueance of the certificates. What happened is that at one point, we created so many instances that we hit our limit rate on production certificate. So use the staging environment if you are debuging, and production when it is ready.

2. [Helm configuration file](https://helm.sh/). When you want to apply a new software to your kubernetes cluster, you will probably want to use Helm. For me (as a low level programmer/data scientist), the biggest issue was to don't have full control on what is happening on the server. So basically I had some typos on my configuration files, applying it but nothing was done without knowing why (maybe because I added one extra space in the `.yaml`!).

3. [Pod lifecycle](https://cloud.google.com/kubernetes-engine/docs/concepts/pod). On a kubernetes cluster, when you create a pod (or install something with helm) through a script, it will continue even if the pod is not ready. That is why you should add some flags during your install, or make sure the pod is ready ([this file](https://github.com/neurolibre/terraform-binderhub/blob/1b3d738f7996d8dbe6f3e318e00cf13427bb3a30/cloud-init/kubeadm/master.yaml#L38) for example is here just to say that the node was indeed initialized).

4. [No LBaaS for Ingress](https://blog.getambassador.io/kubernetes-ingress-nodeport-load-balancers-and-ingress-controllers-6e29f1c44f2d). A kubernetes cluster runs on its own network, this sometimes leads to (funny?) moments when you as a sudoer cannot access/view a pod you just created. To connect this network to the external network (public one or on your machine), you need an ingress. Where most of people uses the `LoadBalancer` service from their cloud service, we first tried with `NodePort` which exposes the application on a port in your cluster. It was not working when we realized that we don't need such service (we already have an assigned public IP on our instance)! So we choose the third option (sadly not mentionned often) `ClusterIP`, which uses a static IP for your cluster.

## Future considerations
Even if the solution seems to work, they are still some avenue for improvements. Specifically having a load balancer on a separate instance to redirect the users on multiples neurolibre servers (main from other countries, test servers etc..) with just one public IP.

*Loic Tetrel*,