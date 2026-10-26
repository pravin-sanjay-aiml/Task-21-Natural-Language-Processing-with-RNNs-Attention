# Task 21 notebook - what was verified, and what was not

Checked in a sandbox WITHOUT TensorFlow and WITHOUT internet access.

| Check | Result |
|---|---|
| Code cells in the notebook | 64 (20 pure NumPy/Python marked "▶", 44 needing TensorFlow marked "⏳") |
| Syntax of all 64 code cells | all compile |
| Names used before being defined (whole notebook, in order) | none |
| The 20 pure cells re-executed from scratch in a fresh interpreter (cells 2, 6, 10, 24, 55, 63, 69, 73, 78, 85, 87, 90, 92, 94, 96, 98, 105, 106, 112, 118) | all run without error; printed output identical to the stored output in 17/17 text-only cells; the 3 figure cells (24, 85, 90) reproduce their figure - the only text difference is the stored "<Figure>" placeholder |
| The 44 TensorFlow cells (Shakespeare download, IMDb via tfds, TF Hub, distilgpt2, training loops) | NOT executed - no TensorFlow / network here. They still have no stored output. |

To get outputs for all phases: upload task21.zip to run_on_colab.ipynb (Colab already has TensorFlow). FAST = True (cell 2) keeps runs short; set FAST = False for the full-length runs.
Likely trouble spots on Keras 3: tensorflow_hub's KerasLayer (cell 56 is wrapped in try/except with HUB_OK) and the optional transformers cell (115).
