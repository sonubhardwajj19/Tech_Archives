## LLM
- LLM stands for Large Language Model.
- Let's break the name down.
    - Large: It contains a large number of learned parameters.
    - Language: It is trained to process and generate human language.
    - Model: It is a mathematical system that learns patterns from data
- An LLM is a **neural network** trained on enormous amounts of data to understand patterns in language and generate text.
 
 ## Neural Network
 - A neural network is a mathematical system that learns patterns from data and uses those patterns to make predictions.
 - What is an **artificial neuron**?
    ```
        The basic building block of a neural network is an artificial neuron.

        An artificial neuron is a mathematical function that:
            1. Receives input values.
            2. Multiplies them by weights.
            3. Adds a bias.
            4. Applies an activation function.
            5. Produces an output.
    ```
    ## 1. Understanding weights
    - Weights determine how much influence each input has on a neuron's calculation.

    ## 2. Bias
    - Bias is another learnable parameter inside a neuron.
    - It allows the neuron to shift its output independently of the input values.
    - Why do we need bias?
        - Without bias, the neuron has **less flexibility** in determining when it should activate.
        - Bias shifts the neuron's response and helps it learn more flexible relationships.

    - Note:-
        - Weights determine how inputs influence the neuron.
        - Bias adjusts the neuron's baseline.
        
    ## 3. Activation function

- ![insideNeuron](./docs/neuron.png)