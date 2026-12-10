# Notes on the original evaluation

Written 10 December 2026 from screenshots of the original notebook outputs (the notebook itself was lost).

## What was reported

The paper and MSc dissertation report accuracies of 96.90% (CNN), 96.54% (LSTM) and 95.29% (GRU).

## What the original outputs show

| Model | Reported figure | What it actually was | Held-out test result in the original outputs |
| --- | --- | --- | --- |
| LSTM | 96.54% | Training accuracy at the final epoch | Confusion matrix: 1,030 real correct, 8,487 real labelled fake, 60 fake missed, 423 fake caught. Test accuracy about 14.5% |
| GRU | 95.29% | Training accuracy at the final epoch | 9,502 real correct, 15 real labelled fake, 436 fake missed, 47 fake caught. Test accuracy 95.49%, but fake recall 9.7% |
| CNN | 96.90% | Not in the screenshots. The closest figure is 96.70% validation accuracy at the final epoch, where the validation set was the test set | Not available: the prediction line called the LSTM model (`model.predict`) instead of `cnn_model`, so the reported confusion matrix is not the CNN's |

Other issues:

- The GRU and CNN fed raw token IDs reshaped to a sequence of length 1, with no embedding layer, so they could not use word order.
- The GRU was trained on the original imbalanced data, not the SMOTE-resampled data described.
- The GAN code used a softmax activation on a single output unit, which always outputs 1, and its generated samples were not shown being used in training.
- The data file had 50,000 rows, while the public EMSCAD release has 17,880. Its source is being confirmed; this repository uses the public release.

## What changed

The corrected protocol in this repository removes duplicates before splitting, keeps a separate validation set for model selection and threshold tuning, reports macro-F1 and PR-AUC against a majority-class baseline, and adds a fine-tuned transformer.
