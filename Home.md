Welcome to the lise-microservices wiki!

## Informations générales

La Container Runtime Interface (CRI) choisi pour ce déploiement est **Docker**.

Informations sur le cluster :
* **Version Docker CE** : 18.09
* **Version Kubernetes** : v1.15.2
* **Nombre d'hôtes** : 3 (1 master + 2 workers)
* **Container Networking Interface** : Calico Project

Liens utiles :
* **Docker**
  * Site officiel : [Docker](https://www.docker.com/)
  * Documentation : [Documentation Docker](https://docs.docker.com/)
* **Kubernetes**
  * Site officiel : [Kubernetes](https://kubernetes.io/)
  * Documentation : [Documentation Kubernetes](https://kubernetes.io/docs/home/)
* **Calico**
  * Site officiel : [Calico](https://www.projectcalico.org/)
  * Documentation : [Documentation Calico](https://www.projectcalico.org/)

## Installation d'un cluster Kubernetes
* [[Préparer les hôtes du cluster]]  
* [[Déployer le cluster Kubernetes]]
    * [[Déployer le CNI Calico]]
    * [[Déployer la Web UI Kubernetes]]