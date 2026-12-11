# kubernetes manifest
 - A manifest defines the desired state for Kubernetes resources, such as Pods, Deployments, Services, etc., in a declarative manner. 
 
 - Original command :-
   ```
    kubectl run nginx --image=nginx --port=80
   ```
 - Manifest :-
  - ![manifest.yml](/DevOps/images/mm.png)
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
    - ![rs.yml](/DevOps/images/rr.png)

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



# Deployment
 - A Deployment is a Kubernetes resource that manages ReplicaSets and allows you to deploy, update, and **roll back** your applications
   - A Deployment doesn't directly manage Pods. It manages ReplicaSets, and ReplicaSets manage Pods.
      ```
        Let's understand what that actually means.

        Suppose you've developed a Node.js application and want to run it inside Kubernetes. 
        You want 3 instances of your application running so that if one Pod crashes, the application can continue serving requests through the other Pods.

        You already know that a ReplicaSet can maintain three Pods. But imagine that you've released a new version of your application. Now you want to replace the old version with the new one without bringing down your entire application.

        A ReplicaSet alone doesn't provide the complete application rollout and rollback management that you need. This is where Deployments come in.

        A Deployment manages ReplicaSets and provides features like rolling updates, rollbacks, and rollout history. It allows you to declare how your application should run, and Kubernetes works towards maintaining that desired state.

      ```
 - What happens internally??

      ```
        The Deployment controller notices that the Pod template has changed. Since the image has changed from v1 to v2, the existing ReplicaSet's Pod template no longer represents the desired configuration.

        Instead of modifying the existing ReplicaSet's Pods directly, the Deployment creates a new ReplicaSet for v2.

        The old ReplicaSet still exists, but the Deployment starts scaling down its Pods while scaling up the new ReplicaSet's Pods.

        This is called a Rolling Update.
      ```

   - Deployment creates a new ReplicaSet, gradually shifts from the old ReplicaSet to the new one, and maintains rollout history so you can roll back if needed.

 - In production we only create depolyment.yml and not => rs.yml and pods
     - ![deployment.yml](/DevOps/images/dd.png) 

- Once u apply deployment using deployment.yml or create deployment using the command 
   ```
    kubectl create deployment nginx-deployment --image=nginx --port=80 --replicas=3
   ```

   - a series of events occurs :- 
   ```
   -> Step-by-Step Breakdown:

    1. Command Execution:
       You execute the command on a machine with kubectl installed and configured to interact with your Kubernetes cluster.

    2. API Request:
      kubectl sends a request to the Kubernetes API server to create a Deployment resource with the specified parameters.

    3. API Server Processing:
      The API server receives the request, validates it, and then processes it. If the request is valid,
       the API server updates the desired state of the cluster stored in etcd. The desired state now includes the new Deployment resource.
    
    4. Storage in etcd:
      The Deployment definition is stored in etcd, the distributed key-value store used by Kubernetes to store all
       its configuration data and cluster state. etcd is the source of truth for the cluster's desired state.

    5. Deployment Controller Monitoring:
      The Deployment controller, which is part of the kube-controller-manager, continuously watches the API server 
      for changes to Deployments. It detects the new Deployment you created.

    6. ReplicaSet Creation:
      The Deployment controller creates a ReplicaSet based on the Deployment's specification. The ReplicaSet is 
      responsible for maintaining a stable set of replica Pods running at any given time.
    
    7. Pod Creation:
      The ReplicaSet controller (another part of the kube-controller-manager) ensures that the 
      desired number of Pods (in this case, 3) are created and running. It sends requests to the API server to create these Pods.

    8. Scheduler Assignment:
      The Kubernetes scheduler watches for new Pods that are in the "Pending" state. It assigns these 
      Pods to suitable nodes in the cluster based on available resources and scheduling policies.
    
    9. Node and Kubelet:
      The kubelet on the selected nodes receives the Pod specifications from the API server. It then pulls 
      the necessary container images (nginx in this case) and starts the containers.

   ```

# Service
 - In Kubernetes, every Pod gets its own IP address, but these IP addresses are generally private IPs within the cluster's networking. This means they are not directly accessible from outside the cluster. Although Pods can communicate with each other using their IP addresses, relying on those IPs is not a good practice because Pods are temporary, and their IP addresses can change whenever they are recreated.

 - In Kubernetes, a "Service" is an abstraction or the kubernetes resource that defines a logical set of Pods and a policy by which to access them. Kubernetes Services provide a way to expose applications running on a set of Pods as network services. Here are the key points about Services in Kubernetes:-
  
  - key concepts :-
    ```
    1. Pod Selector: Services use labels to select the Pods they target.
         A label selector identifies a set of Pods based on their labels.


    2. Service Types:
        -> ClusterIP: Exposes the Service on an internal IP in the cluster. This is the default ServiceType. 
           The Service is only accessible within the cluster.

        -> NodePort: Exposes the Service on each Node’s IP at a static port (the NodePort). 
           A ClusterIP Service, to which the NodePort Service routes, is automatically created.
           You can contact the NodePort Service, from outside the cluster, by requesting <NodeIP>:<NodePort>.

        -> LoadBalancer: Exposes the Service externally using a cloud provider’s load balancer. 
           NodePort and ClusterIP Services, to which the external load balancer routes, are automatically created.

    3. Endpoints: These are automatically created and updated by Kubernetes when the Pods selected by a Service's selector change.    

    ```