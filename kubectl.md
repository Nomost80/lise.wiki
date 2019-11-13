### Labéliser les nodes

Pour s'y retrouver, il peut être intéressant de labelliser les nodes, par exemple en tant que 'worker' : 

`# kubectl label node <node> node-role.kubernetes.io/worker=worker`

On peut obtenir le résultat suivant :

```
# kubectl get nodes
NAME    STATUS   ROLES    AGE    VERSION
k8sm    Ready    master   133m   v1.16.2
k8sn1   Ready    worker   74m    v1.16.2
k8sn2   Ready    worker   33m    v1.16.2
```