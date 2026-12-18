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
                   PII(Personally Identifiable Information) removal. Detect and strip personal information like addresses and ID numbers.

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
 - is basically a internet document simulator on a token level
 - it can generate token sequences that has same kind of statistics as the internets document.
 - It predicts the next token. Run inference on it and it continues whatever text you give it, in the style of internet document.

   - ![baseModel](./docs/base.png)


