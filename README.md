# Shiva_Kumar_TokenFair – Task 1: Tokenizer Baseline Measurement

## Project Overview

This project measures how efficiently the original Qwen2.5-0.5B tokenizer handles English and Indian languages using the FLORES+ dataset.

The experiment compares tokenization efficiency using:
- Tokens per sentence
- Fertility
- Bytes per token
- Ratio versus English
- Fragment share

### Languages Tested

| Language | FLORES+ Code |
|---|---|
| English | eng_Latn |
| Hindi | hin_Deva |
| Kannada | kan_Knda |

**Dataset:** `openlanguagedata/flores_plus`  
**Split:** `devtest`  
**Samples:** First 200 aligned sentences per language  
**Tokenizer:** `Qwen/Qwen2.5-0.5B`

## How to Run

1. Open `Untitled0.ipynb` in Google Colab.
2. Install the required Python libraries if they are not already installed.
3. Add your Hugging Face access token as a Colab Secret named `HF_TOKEN`.
4. Enable notebook access to the secret.
5. Run the notebook cells sequentially.
6. The notebook downloads the FLORES+ dataset, tokenizes the sentences, calculates metrics and generates the analysis files.

### Dependencies

- transformers
- datasets
- pandas
- matplotlib
- huggingface_hub

## Repository Structure

```text
tokenfair-task1/
├── Untitled0.ipynb
├── README.md
├── NOTE.md
└── results/
    ├── metrics.csv
    ├── tokens_per_sentence.png
    └── fragments_examples.md
```

## AI and External Help

- AI was used for guidance on Hugging Face authentication and loading the FLORES+ dataset.
- AI helped explain tokenizer concepts, including byte-level tokenization, token fragments and replacement characters.
- The code was executed and the experimental results were obtained in Google Colab.
- The Qwen tokenizer and FLORES+ dataset were obtained from Hugging Face.
- For some other doubts I got help by project mentor "shubhtakkar"

## Three Things I Learned

1. Tokenization efficiency differs significantly across languages. In my experiment, Kannada required approximately 6.88 times as many tokens per sentence as English.

2. Fertility measures how many tokens are generated per whitespace-separated word. Kannada had a fertility of 11.5982, compared with 1.2895 for English.

3. Byte-level tokenization can split UTF-8 characters across multiple tokens. Individual token decoding can therefore produce the replacement character `�`, which helps identify incomplete byte fragments.

## One Thing I Still Don't Understand

I still want to understand exactly how Byte Pair Encoding (BPE) learns and decides which byte or character sequences should be merged into tokens during tokenizer training, and why some languages receive much better vocabulary coverage than others.

## Results

In the tested languages, English had the lowest token count, followed by Hindi and Kannada. These results suggest that the tokenizer handles English more efficiently than the two tested Indian languages.
