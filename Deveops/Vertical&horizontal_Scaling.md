# Scaling 
 - Scaling means increasing or decreasing the resources of a system to handle changes in workload or traffic.
   
   ## Why do we need scaling ?
     - **Handle more traffic**: Support more users without slowing down.
     - **Improve performance**: Keep the application fast and responsive.
     - **Prevent server crashes**: Avoid overloading the server.
     - **Cost optimization**: Reduce resources when traffic is low.
     - **High availability**: Keep applications running reliably.


# Vertical scaling
  - Vertical scaling means increasing the size of your machine to support more load. It means increasing or decreasing the resources of an existing server. 
  - Instead of adding more servers, we make our existing server more powerful. 

  - Vertical scaling benefits both, but multi-threaded applications can take better advantage of additional CPU cores through parallel execution. 
      - For single threaded language , it helps a single thread execute tasks faster (although it cannot execute multiple threads simultaneously).
      - For Multi-threaded languages it is useful because we can increase the number of CPU cores and RAM, allowing multiple threads to execute in parallel.

      ![vertical1](./images/v1.png)
      ![vertical1](./images/v2.png)

      