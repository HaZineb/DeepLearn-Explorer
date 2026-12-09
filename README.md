# DeepLearn Explorer

DeepLearn Explorer is a collection of PyTorch experiments across tabular classification, computer vision, and sequence modeling. I designed, implemented, ran, and documented the experiments as an **individual academic project** at the **École Marocaine des Sciences de l’Ingénieur (EMSI)** in **June 2026**.

## Experiments

| Area | Data | Experiments |
| --- | --- | --- |
| Tabular classification | Wisconsin Diagnostic Breast Cancer dataset from scikit-learn | Compare two MLP implementations, examine weight initialization, and save and reload model weights. |
| Computer vision | Fashion-MNIST | Compare an MLP and CNN, check manual cross-correlation and pooling against PyTorch, and inspect feature maps under controlled architectural changes. |
| Sequence modeling | English–French sentence pairs | Compare RNN, LSTM, and GRU models, examine gradient clipping, and evaluate a Seq2Seq model with greedy and beam decoding. |

The [executed notebook](notebook.ipynb) records the experimental protocols, learning curves, classification metrics, confusion matrices, feature maps, and BLEU evaluation. Its [HTML export](notebook.html) can be downloaded and opened in a browser without Jupyter. The experiments were run in a CPU environment, as recorded in the notebook. The sequence evaluation illustrates the behavior of a small academic model under the notebook's chosen settings.

## Selected results

**Fashion-MNIST CNN.** The original training and validation loss curves both decrease over the five recorded epochs.

![Training and validation loss for the simplified LeNet CNN](docs/images/fashion-mnist-cnn-learning-curves.png)

**Recurrent gradient clipping.** In this controlled run the gradient norms with and without clipping overlap across the displayed mini-batches. The figure shows the observed behavior under this configuration.

![Gradient norms with and without clipping over ten mini-batches](docs/images/recurrent-gradient-clipping.png)

## Run the notebook

Use Python 3.11 and [uv](https://docs.astral.sh/uv/). From the repository root:

```bash
uv sync --locked --group notebook
uv run --locked --group notebook jupyter lab
```

Open `notebook.ipynb` and run the cells in order. The notebook selects an available device and downloads Fashion-MNIST and the English–French corpus when needed. Keep internet access available for the initial data download. Generated data, checkpoints, and report assets are excluded from Git.
