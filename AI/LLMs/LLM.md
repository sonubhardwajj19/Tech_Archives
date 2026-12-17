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
    - An activation function is a mathematical function applied to a neuron's output to determine what value it passes to the next layer.
     ### Why do we need activation function ?
      - Its primary purpose is to introduce **non-linearity** into neural networks.
      - Without activation functions, multiple neural network layers would behave like a single linear transformation.
      - With non-linearity, networks can learn complex patterns and relationships in data.

    - example :- ReLU, GELU, sigmoid

- ![insideNeuron](./docs/neuron.png)


 ## Tokens
  - Tokens are the units that models use to process text. A token can represent a character, part of a word, a whole word, or punctuation. Spaces also affect how text is divided into tokens.

 - A token count is not the **same as a word count**. The same text can produce different token counts depending on the model, its encoding, and the language.

   ###  How text becomes tokens ?
   - Computers can only do math, so every piece of text has to become numbers before a model can touch it. That happens in **layers**.
   
    ### Layer 1: Text to tokens
     - The text is cut into chunks called tokens.
        - "I love chai" → I |  love |  chai  or "Tokenization is useful" might become: Token | ization |  is |  useful
     ```
     Why not split into single letters or whole words?

        -> Letters only: the vocabulary is tiny, but sequences get very long and slow,
           and a single letter carries little meaning.

        -> Whole words only: the vocabulary would need millions of entries, and any 
           new or misspelled word would break it.
 
        -> Tokens (word pieces): a middle ground. Common words stay whole,
           rare words get split, so any text can be represented.
    ```

    ### Layer 2: Tokens to IDs
      - a number representing that piece of text
      - So "I love chai" becomes say [40, 3021, 88412]. At this point it is only a label. The number **3021** doesn't mean "love is bigger than I." 
      - It's like a roll number in a class, just an identity.

    ### Layer 3: IDs to embeddings
    - An ID alone carries no meaning, so each ID is converted into a long list of numbers called a vector or **embedding**, often hundreds or thousands of numbers long.

    - Basically embedding are like coordinates of word in a huge high-dimensional space of meaningful-words (imagine like a space say spherical with meaningful words) and the words more related or similar in context are placed together based on a lot of mathematical calculations during training.


     ```
        love → [0.21, -0.54, 0.88, ... ] (e.g. 4,096 numbers)

        You can think of this list as coordinates in a huge "meaning space."
        During training, the model adjusts these numbers so that:

          - Words used in similar contexts end up close together (love near like, adore)
          - Unrelated words end up far apart (love far from carburetor)

        This is where meaning actually comes from. The model learned it from reading enormous amounts of text.

    ```

    ### Layer 4: The model does math on these vectors
     
     - The vectors pass through many layers of matrix multiplication (the transformer). 
     - Each layer mixes information between tokens, so the model figures out context, like whether "bank" means a river bank or a money bank.

    ### Layer 5: Numbers back to text

     - The model's job at the end is to answer one question: "What is the next token?" Then it repeats.

      ```
      for example 
      user sends  "The capital of india is " 

        Step 1: The model finishes its math.
        After all the layers, it has a final list of numbers that represents "what should come next".

        Step 2: It gives every token a probability.
        At the end, the model outputs a probability for every token
        eg:-
                    Token	     Chance
                    New	     80%
                    Delhi	     10%
                    Mumbai     3%
                    banana     0.00001%

        
        NOTE :- The probabilities come from patterns the model learned in training. It has 
        seen "capital of India is New Delhi" many times, so  New scores highest.

        Step 3: It picks one token.
        Usually the top one:  "New".

        Step 4: The token ID is converted back to text.
        The same lookup table is used in reverse: ID →  New.

        Step 5: The new token is added to the input and the loop restarts.


            "The capital of India is"

            → " New"     → "The capital of India is New"
            → " Delhi"   → "The capital of India is New Delhi"
            → "."        → "The capital of India is New Delhi."
            → [END]      → stop

        The model produces one token at a time, not a whole sentence at once. Each token is chosen by probability, based on all the context before it.

        A full answer is just this loop repeated hundreds of time

    ```



 ## Input and output tokens
   
   - 1. **Input Tokens**
        - Everything you send to the LLM.

        This includes:
        - Your prompt.
        - System instructions.
        - Previous conversation history.
        - Context or documents you provide.

   - 2. **Output Tokens**
        - Everything the LLM generates in response.
        - LLMs generate output tokens one at a time, repeatedly predicting the next token based on the previous context.
 ## Latency
  - The time taken by the LLM system to respond to your request.

   - there are two important things :-
     ### 1. A. Time to First Token 
     - How long does it take before the LLM starts generating its first token?

     ### 2. B. Generation Speed (Tokens per Second)
     - How quickly does the model generate subsequent tokens


     ```
     Non-streaming: The application waits until the complete response is ready.
     Streaming: The application receives and displays output as it becomes available.

     Streaming doesn't necessarily make the model generate tokens faster. It makes the response visible earlier.

      This is why ChatGPT can start showing an answer while it is still generating the rest.
    
     ```

  - ![prefil,decode,kv](./docs/pre.png)