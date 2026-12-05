# Capacity Estimation
 - means predicting how much infrastructure and resources your application will need to handle its expected workload.

  - This is a common system design interview where they’ll ask you 
       1. how would you scale your server
       2. how do you handle spikes
       3. How can you support a certain SLA given some traffic (SLA stands for Service Level Agreement).
            - SLA is a formal agreement between a service provider and its customer that defines the expected level of service.
            - In simple words:
            - It tells the customer what level of service the provider promises to deliver.

            - Example :-
                - Imagine a service has a 99.9% availability SLA.
                This means the provider commits to making the service available 99.9% of the time, subject to the SLA's conditions.

  - Answer usually requires a bunch of :-
     1. paper math
     2. Estimating requests/s
     3. Assuming / monitoring how many requests a single machine can handle
     4. Autoscaling machines based on the load that is estimated from time to time



- # PAYTM app
    ![paytm](./images/paytm.png)

- # CHESS app / Chat-app
    ![chess](./images/chess.png)
   

- # Vedio-transcoder
   ![vt](./images/vedt.png)   

   - Transcoding is computationally expensive. A single video might take several minutes to process.
   - You don't want your API server to sit there processing the entire video.
   - Instead, you create a background job processing architecture.

   ![vedioTranscoding](./images/vtt.png)

     