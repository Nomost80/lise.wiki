### Utilisation de kubeadm

* Regénérer un token pour join une nouveau node (+24h après l'init du cluster) : 

  `# kubeadm generate token`
 
   Modifier ensuite le `--token` dans la commande `kubeadm join` pour pouvoir joindre le nouveau node. Vérifier 
   ensuite :

  `# kubeadm token list`

  
