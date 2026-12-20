# building an LLM 
 - process has two parts: training the model, and using the trained model (inference).
 - ![LLM_lifeCycle](./docs/LLMlife.png)

 ## Training
  ### Pretraining
   - Pretraining has five parts, and each one feeds the next. The goal is to turn a huge pile of internet text into a base model that predicts the next token well.
   -![preTraining](./docs/preT.png)


  ### 1. Downloading and cleaning the internet
   - Where it comes from. The raw source is **Common Crawl**, an organization that has crawled the web since 2007. It starts from seed pages, follows links, and saves what it finds. By 2024 it had indexed billions of pages.

   - Why it needs cleaning. Raw crawl data is messy, so companies build filtered versions. Example:- Hugging Face's FineWeb . It comes to about 44 TB, which fits on a handful of hard drives. It holds roughly 15 trillion tokens.


        - The cleaning steps run in this order:-
            ```
                -> URL filtering. Drop pages from blocklists of malware, spam, adult, and similar sites.

                -> Text extraction. Turn raw HTML into plain text by stripping navigation, CSS, and markup.

                -> Language filtering. A classifier keeps pages that are mostly English (for example, at least 65%). 
                   This is a design choice: a company that filters out other languages gets a model that is worse at them.

                -> Quality filtering and deduplication. Remove low-quality and repeated content.
                   PII(Personally Identifiable Information) removal. Detect and strip personal information like
                    addresses and ID numbers.

            ```

### 2. Tokenization: text to numbers

- A neural network needs a one-dimensional sequence of symbols from a fixed set. Text has to be converted into that form.
- The path from text to tokens goes through three representations:
    - Bits. The sequence is very long, with only 2 possible symbols(0 and 1). Because using only two symbols will result in extremly large sequence.
    - Bytes. The sequence is 8 times shorter, with 256 possible symbols.
    - Tokens. This is the form the model actually uses, produced by Byte Pair Encoding (BPE).  
     ```
     Example ~ 5000 text characters
        ~= 40,000 bits (with vocabulary size of 2 tokens bits 0/1)
        ~= 5000 bytes  (with vocabulary size of 256 tokens: bytes)
        ~= 1300 GPT-4 tokens  (with vocabulary size 100,277)
     ```
- BPE works like this:

    - Find the most frequent pair of adjacent symbols in the data.
    - Create a new symbol for that pair and replace every occurrence.
    - Repeat until the vocabulary reaches the size you want.


### Base model 
 - is basically a **internet document simulator** on a token level
 - it can generate token sequences that has same kind of **statistics** as the internets document.
 - It predicts the next token. Run inference on it and it continues whatever text you give it, in the style of internet document.

   - ![baseModel](./docs/base.png)



- ![difference](./docs/diff.png)


### Post-training
  - we convert our LLM model (internet document simulator) into something that behaves like an assistant.
  - Post-training has three types, and each differs only in where the training signal comes from:
      - SFT (Supervised Fine-Tuning) : examples of good conversations to imitate.
      - RL (Reinforcement Learning) : practice problems with checkable answers, where correct attempts are rewarded. Reward is a numerical score given to a model based on how good or bad its response is.
      - RLHF (Reinforcement Learning from Human Feedback) : a model trained on human rankings acts as the judge, for things with no right answer.



    ### Hallucination or factuality 
    - A hallucination is when the model states something false, confidently, as if it were fact. For example, if you ask about a person who doesn't exist, it may write a full biography with a birthplace, a career, and awards, all invented.

        - Why it happens ???
            ```
            The model doesn't look facts up. It writes one token at a time, picking whatever is statistically 
            likely to come next.
        
            Two things make that go wrong:

            1. It learned to sound confident. In its training conversations (SFT), every answer to "Who is X?"
             is a confident, factual reply. The model copies that style. It never learned the habit of saying "I don't know."
                
            2. Weak memory still produces an answer. For a famous person, the model's memory is strong, 
            so the answer is right. For an unknown name, the memory is faint, but the style says "answer confidently," 
            so it produces something plausible-sounding. Once the first words are written, the rest follows from them.
            ```
    
   - So a **hallucination is the model imitating the form of a good answer without having the content**.

## Fixes 
  
### Fix 1. Probing the model, then teaching it to say "I don't know"
- The idea is to find out what the model actually knows, and then train it to admit what it doesn't. This follows the approach described for **Meta's Llama 3**. 
- Here is the process:- 
  - ![fix1](./docs/fix1.png)
   
   ```
      - If the model is guessing, the answers change from one try to the next. Asking repeatedly separates real knowledge from guessing.

      - Why the training works => The model seems to have some internal signal of uncertainty.
        These examples teach it: when I feel unsure about this kind of question, say I don't know.
   ```

### Fix 2: let the model look things up or use tools
- In this approach the model is given a search tool. When it isn't sure, ***it emits special tokens requesting a search***, the program runs the search, and the results are pasted into the ***context window***. The model then answers from that text. 

    - This works because of two kinds of memory:
        - Knowledge in the parameters == like something you read a month ago.
        - Knowledge in the tokens of the context window == Working memory , like a page open in front of you. 



### Model needs token to think
- A model produces each token with a fixed, limited amount of ***computation***, because the network has a fixed number of layers. One token can't hold a long calculation. So the model needs to spread its work across many tokens.
   - consider the following two scenarios :- 
   - ![thinking](./docs/think.png)

- why first one is worse and the second output is far more better ??
   -  **Answer** first. The model has to produce "$3" as its very first token. That means the entire calculation must happen inside a single forward pass (that means u are trying to do whole long computation in one single token paas). This often fails, and the explanation that **follows** is written after the fact to **match** whatever number came out.

   - **Steps** first. The model writes each intermediate result into the context. Every token does a small piece of the work, and the next tokens can read what was already written. The final answer is easy because the hard parts are already on the page.

    ```
    Things to keep in mind :-

        1. Good answers put the reasoning before the final answer.

        2. For arithmetic, it's more reliable for the model to use code, a program that computes exactly, 
        than to calculate in its head. 
        Because the model can copy/paste very effectively because they are dealing with
        token and not the actual input so they copy tokens and before pasting converts them back to original input. 

        
    ```



### Reinforcement learning
 - The final answer is known, the model tries many solutions and finds out which ones reach the right answer.

  - think of it as :-
    - ![rl](./docs/dia.png)
