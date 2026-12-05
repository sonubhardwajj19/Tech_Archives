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


    ## If javascript is single-threaded then how can it perform asynchronous tasks ??
      - ***JavaScript itself executes your JavaScript code on a single main thread, but its runtime(browser(chrome),node.js) provides mechanisms to handle asynchronous operations outside that execution flow.***


      -  ![javascript](./images/js.png)

      - 1. JavaScript is single-threaded: It has one main call stack and executes one piece of JavaScript code at a time.
      - 2. JavaScript Runtime: JavaScript runs inside an environment like a browser or Node.js, which provides additional capabilities to handle asynchronous operations.
      - 3. Web APIs: Browser-provided features that handle operations like timers (setTimeout), network requests (fetch) and DOM events outside the main JavaScript execution flow.
      - 4. ***Call Stack***: Executes JavaScript functions. Follows LIFO (Last In, First Out).
      - 5. ***Callback Queue*** (Task Queue): Stores callbacks waiting for execution, such as setTimeout callbacks.
      - 6. ***Microtask Queue***: Stores Promise callbacks (.then(), .catch(), .finally()). Microtasks have priority over the next task in the task queue.
      - 7. ***Event Loop***: Checks whether the **call-stack** is empty and coordinates the execution of queued callbacks.



- You can start multiple node projects then? If there are 8 cores, then just start 8 projects **?**
   - This, ofcourse has a lot of problems
      - Just ugly to do this, keep track of the processes that are up and down
      - Processes will have port conflicts, you’ll have to run each process on a saparate port


 - ***This is where the cluster module comes into the picture***
 
 # Cluster Modules 
 - It allows us to create multiple Node.js processes that can share the same server port.
 - Instead of running one Node.js process, we can run multiple processes.
   
 - ***Node.js Cluster does not make a single process multithreaded. Instead, it creates multiple independent Node.js processes (workers) that can handle tasks simultaneously.**

     - Node.js Cluster = Multiprocessing
     - Worker Threads = Multithreading

   
  # primary and worker processes
  1. Primary process :- The original process that starts your application.
      - Its responsibilities:
        - Check the number of CPUs.
        - Create workers using cluster.fork().
        - Monitor workers.
        - Create replacement workers if they crash.

  2. Worker process :- The child processes created by the primary process.
      - Their responsibilities:
        - Create the Express application.
        - Handle incoming HTTP requests.
        - Execute your backend code.
