## Déploiement du Kubernetes Master

Une fois que les hôtes du cluster sont prêts, il convient ensuite de déployer le cluster. Nous utiliserons kubeadm pour cela. 

#### Configurer le manifest pour Calico (optionnel)

Par défaut Calico utilise le CIDR '192.168.0.0/16' (65 536 adresses), ce qui peut-être pénalisant dans certaines configurations réseaux (ex: en homelab). Nous allons la modifier.

* Editer le YAML pour changer le CIDR 

  `# wget https://docs.projectcalico.org/v3.10/manifests/calico.yaml`

  `# vi calico.yaml`

  Se rendre aux lignes 619-620 et éditer la value : 

  ```
  - name: CALICO_IPV4POOL_CIDR
    value: "192.168.0.0/16"   
  ```
  vers 
  ```
  - name: CALICO_IPV4POOL_CIDR
    value: "10.0.0.0/23"
  ```

#### Déployer le cluster

* Initialiser le cluster sur la master node : 

  `# kubeadm init --pod-network-cidr=10.0.0.0/23 --node-name <le nom de votre node>`

* Une fois le cluster initialisé, **pensez à sauvegarder la ligne 'kubeadm join...'** pour pouvoir joindre les noeuds à votre cluster.

* Effectuer les opérations suivantes pour sauvegarder la configuration pour kubectl : 

  ```
  mkdir -p $HOME/.kube
  cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  chown $(id -u):$(id -g) $HOME/.kube/config
  ```

* Ensuite, il suffit simplement de déployer le CNI sur le cluster à l'aide du manifest modifié précédemment : 

  `# kubectl apply -f calico.yaml`

## Déploiement des Kubernetes Workers (minions)

Dès lors que le master est initialisé et prêt, il convient d'ajouter des nœuds pour accueillir les diverses charges du cluster.

Il suffit simplement d'exécuter la commande 'kubeadm join' que vous avez récupéré sur le master suite à son initialisation : 

`# kubeadm join 192.168.1.210:6443 --token <token> --discovery-token-ca-cert-hash <discovery token> --node-name <le nom de votre node worker>`

Enfin, il est possible de vérifier que tout fonctionne : 

```
# kubectl get nodes
NAME    STATUS   ROLES    AGE    VERSION
k8sm    Ready    master   130m   v1.16.2
k8sn1   Ready    <none>   71m    v1.16.2
k8sn2   Ready    <none>   31m    v1.16.2
```

```
# kubectl get pods --all-namespaces
NAMESPACE     NAME                                       READY   STATUS    RESTARTS   AGE
kube-system   calico-kube-controllers-6b64bcd855-672lj   1/1     Running   0          123m
kube-system   calico-node-gknrt                          1/1     Running   0          27m
kube-system   calico-node-kn9gh                          1/1     Running   0          123m
kube-system   calico-node-w4g8z                          1/1     Running   0          67m
kube-system   coredns-5644d7b6d9-cd95b                   1/1     Running   0          125m
kube-system   coredns-5644d7b6d9-tx4rj                   1/1     Running   0          125m
kube-system   etcd-k8sm                                  1/1     Running   0          124m
kube-system   kube-apiserver-k8sm                        1/1     Running   0          125m
kube-system   kube-controller-manager-k8sm               1/1     Running   0          125m
kube-system   kube-proxy-2zh6n                           1/1     Running   0          125m
kube-system   kube-proxy-7glcb                           1/1     Running   0          67m
kube-system   kube-proxy-cnsr9                           1/1     Running   0          27m
kube-system   kube-scheduler-k8sm                        1/1     Running   0          125m
```

