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