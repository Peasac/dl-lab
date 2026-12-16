# Deep Learning Lab — Experiments 9, 10, 11

Each folder has the notebook and its dataset, so nothing has to be downloaded from the internet while it runs.

Get one experiment (needs Node.js):

```
npx degit Peasac/dl-lab/exp9 exp9
npx degit Peasac/dl-lab/exp10 exp10
npx degit Peasac/dl-lab/exp11 exp11
```

Then open the `.ipynb` inside that folder and run all cells.

| Folder | Experiment | Dataset files |
|---|---|---|
| exp9 | CNN on CIFAR-10 | cifar10_part1.npz, cifar10_part2.npz |
| exp10 | CNN on CIFAR-100 with L2 + Dropout | cifar100_part1.npz, cifar100_part2.npz |
| exp11 | VGG-like CNN on EuroSAT | EuroSAT_RGB.zip (unzipped automatically) |

The CIFAR data is split into two files because GitHub does not allow files over 100 MB.
