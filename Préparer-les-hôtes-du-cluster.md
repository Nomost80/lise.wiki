_La procédure suivante couvre la préparation des hôtes Kubernetes sur CentOS 7.6 (1810) uniquement_

Avant l'installation et le déploiement d'un cluster Kubernetes, quelques étapes sont nécessaires afin d'assurer le fonctionnement idéal du cluster.

## Etapes préliminaires

* La première étape consiste à activer le module noyau "br_netfilter" sur tous les hôtes du cluster, ce qui est requis par Kubernetes :

  `# modprobe br_netfilter`

* La commande modprobe permet le chargement d'un module noyau durant l'exécution, mais celà n'est pas persistant après un redémarrage des serveurs. Créer le fichier `/etc/sysctl.d/k8s.conf` et ajouter les lignes suivantes : 

  ```
  net.bridge.bridge-nf-call-ip6tables = 1
  net.bridge.bridge-nf-call-iptables = 1
  net.ipv4.ip_forward = 1
  ```
  
* Appliquer les règles sysctl directement : 

  `# sysctl --system`

* Il convient ensuite de changer l'état de SELinux d'enforced à permissive pour éviter les problèmes à l'exécution de Kubernetes : 

  `# setenforce Permissive`
  
  Editer le fichier `/etc/selinux/config` :
  ```
  SELINUX=permissive
  SELINUXTYPE=targeted
  ```

## Installation de Docker-CE

* 
  