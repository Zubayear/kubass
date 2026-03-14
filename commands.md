╰─❯ kubectl get no
NAME                         STATUS   ROLES           AGE   VERSION
love-cluster-control-plane   Ready    control-plane   46s   v1.33.0
love-cluster-worker          Ready    <none>          31s   v1.33.0
love-cluster-worker2         Ready    <none>          32s   v1.33.0
love-cluster-worker3         Ready    <none>          31s   v1.33.0

## Namespaces (https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
╰─❯  k get ns
NAME                 STATUS   AGE
default              Active   12h
kube-node-lease      Active   12h
kube-public          Active   12h
kube-system          Active   12h
local-path-storage   Active   12h

## Pod
╰─❯ k get pods -n nginx
NAME        READY   STATUS              RESTARTS   AGE
nginx-pod   0/1     ContainerCreating   0          51s

╰─❯ k exec -it nginx-pod -n nginx -- bash
root@nginx-pod:/#

╰─❯ k describe pod/nginx-pod -n nginx

╰─❯ k delete -f pod.yml
pod "nginx-pod" deleted from nginx namespace

## Deployment
╰─❯ k get deployment -n nginx
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           27s

╰─❯ k scale deployment/nginx-deployment -n nginx --replicas=5
deployment.apps/nginx-deployment scaled

╰─❯ k get pods -n nginx -o wide