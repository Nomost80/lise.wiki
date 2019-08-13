_La procédure suivante couvre la préparation des hôtes Kubernetes sur CentOS 7.6 (1810) uniquement_

Avant l'installation et le déploiement d'un cluster Kubernetes, quelques étapes sont nécessaires afin d'assurer le fonctionnement idéal du cluster.

## Etapes préliminaires

* Activer le module noyau "br_netfilter" sur tous les hôtes du cluster, ce qui est requis par Kubernetes

  `# modprobe br_netfilter`

* La commande modprobe permet le chargement d'un module noyau durant l'exécution, mais celà n'est pas persistant après un redémarrage des serveurs. Créer le fichier `/etc/sysctl.d/k8s.conf` et ajouter les lignes suivantes :

  ```
  net.bridge.bridge-nf-call-ip6tables = 1
  net.bridge.bridge-nf-call-iptables = 1
  net.ipv4.ip_forward = 1
  ```
  
* Appliquer les règles sysctl directement 

  `# sysctl --system`

* Changer l'état de SELinux d'enforced à permissive pour éviter les problèmes à l'exécution de Kubernetes

  `# setenforce Permissive`
  
  Editer le fichier `/etc/selinux/config`
  ```
  SELINUX=permissive
  SELINUXTYPE=targeted
  ```

## Installation de Docker-CE 18.09

* Installer tout d'abord les dépendances pour Docker-CE

  `# yum install -y yum-utils device-mapper-persistent-data lvm2`

* Ajouter le repository YUM

  `# yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`

* Installer Docker-CE à la version requise (18.09)

  `# yum install -y docker-ce-18.09.8-3.el7.x86_64 docker-ce-cli-18.09.8-3.el7.x86_64 containerd.io`

* Démarrer le service Docker et activer le démarrage au boot

  `# systemctl enable --now docker`

  