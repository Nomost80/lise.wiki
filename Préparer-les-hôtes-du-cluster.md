_La procédure suivante couvre la préparation des hôtes Kubernetes sur CentOS 7 uniquement_

Avant l'installation et le déploiement d'un cluster Kubernetes, quelques étapes sont nécessaires afin d'assurer le fonctionnement idéal du cluster. 

**L'ensemble de cette procédure est à effectuer sur tous les hôtes du cluster !**

## Etapes préliminaires

* Activer les modules noyaux "br_netfilter" et "overlay" sur tous les hôtes du cluster, ce qui est requis par Kubernetes.

  `# modprobe br_netfilter`

  `# modprobe overlay`

* Faire persister le chargement des modules :

  ```
  # cat > /etc/modules-load.d/containerd.conf <<EOF
  overlay
  br_netfilter
  EOF
  ```

* La commande modprobe permet le chargement d'un module noyau durant l'exécution, mais celà n'est pas persistant après un redémarrage des serveurs. Créer le fichier `/etc/sysctl.d/k8s.conf` et ajouter les lignes suivantes :

  ```
  # cat <<EOF >  /etc/sysctl.d/k8s.conf
  net.bridge.bridge-nf-call-ip6tables = 1
  net.bridge.bridge-nf-call-iptables = 1
  net.ipv4.ip_forward = 1
  EOF
  ```
  
* Appliquer les règles sysctl directement 

  `# sysctl --system`

* Changer l'état de SELinux d'enforced à permissive pour éviter les problèmes à l'exécution de Kubernetes

  `# setenforce Permissive`
  
  Editer le fichier `/etc/selinux/config` pour faire persister la configuration SELinux :
  
  `# sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config`

## Installation de containerd

* Installer tout d'abord les dépendances pour containerd

  `# yum install -y yum-utils device-mapper-persistent-data lvm2`

* Ajouter le repository YUM

  `# yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`

* Installer containerd

  `# yum install -y containerd.io`

* Générer la configuration par défaut de containerd

   `# mkdir -p /etc/containerd`

   `# containerd config default > /etc/containerd/config.toml`

* Démarrer le service containerd

   `# systemctl enable --now containerd`

## Configuration du pare-feu

Kubernetes requiert l'ouverture d'un certain nombre de ports sur les pare-feu de vos machines.

* Sur le Kubernetes Master

  `# firewall-cmd --permanent --add-port={6443,2379-2380,10250,10251,10252,10255,179}/tcp`

* Sur les minions (workers)

  `# firewall-cmd --permanent --add-port={10250,10255,30000-32767,179}/tcp`

* Penser à recharger la configuration du pare-feu : 
  
  `# firewall-cmd --reload`

## Configuration NetworkManager pour Calico

**Cette section n'est valable que si vous utilisez NetworkManager et Calico comme CNI sur votre cluster.**

NetworkManager manipule la table de routage pour les interfaces dans namespace réseau par défaut, où les veth Calico sont ancrées pour les connexions aux conteneurs. Ceci peut interférer sur la capacité de routage de l'agent Calico.

* Créez le fichier de configuration suivant dans `/etc/NetworkManager/conf.d/calico.conf` pour empêcher NetworkManager d'interférer avec les interfaces :
  
  ```
  [keyfile]
  unmanaged-devices=interface-name:cali*;interface-name:tunl*
  ```

* Redémarrez NetworkManager

  `# systemctl restart NetworkManager`

## Installer Kubeadm et Kubelet

Kubeadm est un outil Kubernetes certifié pour bootstrap un cluster Kubernetes en suivant les best-practices recommandées. Quant à la kubelet, c'est l'agent qui est sur présent sur les noeuds du cluster afin de faire communiquer les workers avec le/les master(s).

* Installer le repository YUM pour pouvoir installer les composants nécessaires : 

  ```
  # cat <<EOF > /etc/yum.repos.d/kubernetes.repo
  [kubernetes]
  name=Kubernetes
  baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
  enabled=1
  gpgcheck=1
  repo_gpgcheck=1
  gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm- 
  package-key.gpg
  EOF
  ```

* Installer les composants : 

  `# yum install -y kubelet kubeadm kubectl` (kubectl est uniquement nécessaire sur le master node)

* Démarrer la kubelet : 

  `# systemctl enable --now kubelet`

## La suite

Une fois l'ensemble de ces opérations accomplies, il est désormais possible de débuter le déploiement du cluster Kubernetes 

**Etape suivante** : [[Déployer le cluster Kubernetes]]