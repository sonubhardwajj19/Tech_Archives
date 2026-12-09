# kubernetes manifest
 - A manifest defines the desired state for Kubernetes resources, such as Pods, Deployments, Services, etc., in a declarative manner. 
 
 - Original command :-
   ```
    kubectl run nginx --image=nginx --port=80
   ```
 - Manifest :-
   ```
    apiVersion: v1
    kind: Pod
    metadata:
     name: nginx
    spec:
     containers:
     - name: nginx
     image: nginx
     ports:
      - containerPort: 80
   ```
  - Breaking down manifest
    - ![manifest](/DevOps/images/manifest.png)

  - Applying manifest 
   ```
   kubectl apply -f manifest.yml
   ```
- creating a nginx pod and applying
- ![nginxpod](/DevOps/images/nginxPod.png)

- Delete the pod 
   ```
    kubectl delete pod nginx
   ```

# Replicaset
 - A ReplicaSet in Kubernetes is a controller that ensures a specified number of pod replicas are running at any given time. It is used to maintain a stable set of replica Pods running in the cluster, even if some Pods fail or are deleted.
 
- A ReplicaSet continuously compares:
  - Desired state: Number of Pods you want.
  - Actual state: Number of Pods currently running.
 - It takes action whenever they don't match.
- Two scenarios :-
```
1. Actual Pods are fewer than required

Desired = 3, Actual = 2.

ReplicaSet creates 1 new Pod to reach 3.

2. Actual Pods are more than required

Desired = 3, Actual = 5.

ReplicaSet terminates 2 extra Pods to bring the count back to 3
```

- Lets create a replicaset that starts 3 pods
  - create  **rs.yml** file
   ```
  apiVersion: apps/v1
  kind: ReplicaSet
  metadata:
    name: nginx-replicaset
  spec:
    replicas: 3
    selector:
      matchLabels:
        app: nginx
    template:
      metadata:
        labels:
          app: nginx
      spec:
        containers:
        - name: nginx
          image: nginx:latest
          ports:
          - containerPort: 80
  ```

  - apply the manifest 
   ```
   kubectl apply -f rs.yml
   ```
  - get the rs details
  ```
  kubectl get rs 

  NAME               DESIRED   CURRENT   READY   AGE
  nginx-replicaset   3         3         3       23s

  ```

 - check the pods 
  ```
  kubectl get pods

    NAME                     READY   STATUS    RESTARTS   AGE
    nginx-replicaset-7zp2v   1/1     Running   0          35s
    nginx-replicaset-q264f   1/1     Running   0          35s
    nginx-replicaset-vj42z   1/1     Running   0          35s

  ```

  - Note :- ***The naming convention of the pods. The pods are named after the replicaset followed by a unique id (for eg nginx-replicaset-vj42z)***

      - ![replicaset](/DevOps/images/rs.png)

  - important parts of rs.yml
      - ![rs.yml](/DevOps/images/rsyml.png)

   