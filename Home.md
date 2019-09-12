Welcome to the lise-microservices wiki!

## Informations générales

La Container Runtime Interface (CRI) choisi pour ce déploiement est **containerd**.

Informations sur le cluster :
* **Version containerd** : 1.2.6
* **Version Kubernetes** : v1.15.3
* **Nombre d'hôtes** : 3 (1 master + 2 workers)
* **Container Networking Interface** : Calico Project

Liens utiles :
* **containerd**
  * Site officiel : [containerd](https://containerd.io/)
  * Installer containerd dans Kubernetes : [containerd](https://kubernetes.io/docs/setup/production-environment/container-runtimes/#containerd) - **Ne pas prendre changer le cgroup driver !**
* **Kubernetes**
  * Site officiel : [Kubernetes](https://kubernetes.io/)
  * Documentation : [Documentation Kubernetes](https://kubernetes.io/docs/home/)
* **Calico**
  * Site officiel : [Calico](https://www.projectcalico.org/)
  * Documentation : [Documentation Calico](https://www.projectcalico.org/)

## Installation d'un cluster Kubernetes
* [[Préparer les hôtes du cluster]]  
* [[Déployer le cluster Kubernetes]]
    * [[Boostrap le cluster]]
    * [[Déployer le CNI Calico]]
    * [[Bonus : Déployer la Web UI Kubernetes]]