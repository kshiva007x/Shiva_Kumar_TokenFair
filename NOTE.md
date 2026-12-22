# Tokenizer Baseline – Analysis

### 1. Which language is worst, and by how much compared with English?

Kannada performs the worst among the three tested languages. It requires 194.385 tokens per sentence compared with only 28.265 for English. This means Kannada requires approximately 6.88 times more tokens than English.

### 2. Which language is best among the five, and why might that be?

English performs best among our three tested languages, with a fertility of 1.2895 and only 28.265 tokens per sentence. This may be because the tokenizer has learned more frequent English words and patterns during training. Results for the other two languages in the original five-language comparison are not available in this experiment.

### 3. Do languages that share a script behave similarly?

Our experiment includes Hindi and Kannada, which use different scripts. We have not tested Marathi, so we cannot directly compare Hindi and Marathi despite both using Devanagari. More languages sharing the same script would be needed to draw a reliable conclusion.

### 4. What does fragment share tell us?

Fragment share indicates how frequently individual tokens decode into incomplete UTF-8 sequences containing the replacement character. Kannada has a fragment share of 71.35%, compared with 51.11% for Hindi and 0% for English. This suggests that the tokenizer produces more such byte fragments for Kannada.

### 5. What happens to speed and memory on a phone?

More tokens generally mean more computation and memory usage during tokenization and model inference. For example, Kannada requires approximately 6.88 times as many tokens as English for our tested sentences. This can increase processing time and KV-cache memory usage, potentially making responses slower on a phone.

### 6. What surprised me?

I was surprised that Kannada had fewer bytes per token (1.9586) than Hindi (2.7683), even though Kannada required many more tokens per sentence. This shows that the tokenizer represents Kannada text using smaller average byte sequences per token.
