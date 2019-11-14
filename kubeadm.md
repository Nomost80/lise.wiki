### Utilisation de kubeadm

* Regénérer un token pour join une nouveau node (+24h après l'init du cluster) : 

  `# kubeadm generate token`

  `# kubeadm token list`

  Modifier ensuite le `--token` dans la commande `kubeadm join` pour pouvoir joindre le nouveau node.
