# Task-21-Natural-Language-Processing-with-RNNs-Attention


This repository explores Natural Language Processing (NLP) concepts, progressing from foundational Character-level RNNs to advanced Attention mechanisms and Pretrained Language Models.

## Project Overview

The project is structured into progressive phases of sequence modeling:
* **Phase 0 — Setup & Utilities:** Version compatibility configurations, custom `CharTokenizer`, and execution toggle settings.
* **Phase 1 — Sequential Datasets:** Preparing the Tiny Shakespeare dataset, sequence splitting without shuffling, and handling overlapping windows.
* **Phase 2 — Char-RNN Generation:** Text generation, temperature scaling, and comparing stateful vs. stateless RNN architectures.
* **Phase 3 — Sentiment Analysis:** Word-level sequence modeling using the IMDb dataset, subword tokenization, and embedding visualization.
* **Phase 4 — Masking & Pretraining:** Utilizing padding masks for sequence alignment and integrating TF Hub pretrained sentence embeddings.
* **Phase 5 — Encoder-Decoder Networks:** Sequence-to-sequence modeling for date-format conversion, incorporating bidirectional RNNs and beam search decoding.
* **Phase 6 — Attention Mechanisms:** Overcoming RNN memory bottlenecks using Bahdanau and Luong attention models, plus BLEU score evaluation.
* **Phase 7 — The Transformer:** Introduction to self-attention layers and positional encodings.

##  How to Read This Notebook

The notebook cells are categorized for easy navigation:
* ` Pure NumPy/Python cell`: Requires no TensorFlow. These were executed during the notebook build, and the stored outputs represent ground-truth references.
* ` Needs TensorFlow`: Requires TensorFlow/Keras and ideally a GPU/Colab runtime. These cells execute the core deep learning models.

##  Run-Time Knobs
You can control the execution speed using the `FAST` variable in the setup cell:
* `FAST = True` (Default): Runs a quick debug on a 200k-character slice with fewer epochs and steps.
* `FAST = False`: Triggers the full-length training runs for maximum model performance.
