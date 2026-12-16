# Deep Learning Lab — Experiments 1 to 13

Get one experiment (needs Node.js):

```
npx degit Peasac/dl-lab/exp9 exp9
```

Or, with just PowerShell (no git or Node needed):

```
iex(irm raw.githubusercontent.com/Peasac/dl-lab/main/get.ps1)
```

It asks for the experiment number and downloads that folder.

Change `exp9` to any folder below, then open the `.ipynb` inside it and run all cells.

| Folder | Experiment | Data |
|---|---|---|
| exp1 | NumPy tensor operations | none |
| exp2a | PyTorch split, concatenate, stack | none (asks for input) |
| exp2b | NumPy tensor statistics | none (asks for input) |
| exp3 | Perceptron on Iris | built into scikit-learn |
| exp4 | MLP on Iris: activations vs optimizers | built into scikit-learn |
| exp5 | MLP on CIFAR-10 + confusion matrix | cifar10_part1.npz, cifar10_part2.npz |
| exp6 | SimpleRNN on IMDB | downloaded by Keras (about 17 MB) |
| exp7 | LSTM on IMDB | downloaded by Keras (about 17 MB) |
| exp8 | GRU on IMDB | downloaded by Keras (about 17 MB) |
| exp9 | CNN on CIFAR-10 | cifar10_part1.npz, cifar10_part2.npz |
| exp10 | CNN on CIFAR-100 with L2 + Dropout | cifar100_part1.npz, cifar100_part2.npz |
| exp11 | VGG-like CNN on EuroSAT | EuroSAT_RGB.zip (unzipped automatically) |
| exp12 | Denoising autoencoder on Fashion-MNIST | downloaded by Keras (about 30 MB) |
| exp13 | GAN generating flowers (Oxford Flowers 102) | downloaded by TensorFlow Datasets (about 330 MB) |

The CIFAR data is split into two files because GitHub does not allow files over 100 MB.
