# Blood cell classifier with confidence-based review

A small learning project on blood cell images. A simple neural network (CNN) sorts cells into 8 types, and it only gives an answer when it is confident. When it is not confident, the image is flagged for a person to check.

Data: BloodMNIST (from the MedMNIST collection), 8 cell types, 11,959 training images. The 64 x 64 images are shrunk to 32 x 32 so everything runs on a normal CPU.

## What I did

1. Looked at the images and counted the classes (they are not equal in size)
2. Baseline: logistic regression on 16 x 16 images
3. Small CNN (2 conv layers) trained from scratch in PyTorch
4. Checked how often the network is right at different confidence levels, on the validation set
5. Picked a confidence threshold (0.9) using validation only, then tested once on the test set
6. Repeated the training 5 times with different random seeds to see how much results change
7. Looked at each cell type separately

## Results

Metric is balanced accuracy (average of the recall of each class), so small classes count equally.

| Model | Validation | Test |
|---|---|---|
| Logistic regression | 0.746 | - |
| Small CNN, mean of 5 runs | 0.899 (sd 0.012) | 0.880 (sd 0.015) |
| Small CNN, seed 0 only | 0.904 | 0.886 (95% CI 0.875-0.898) |
| Average of the 5 networks | - | 0.903 (95% CI 0.892-0.914) |

The 95% CI comes from resampling the test images 1000 times. It only covers which test images were drawn, not the training randomness. That is why I also report the spread over 5 runs. One run can land anywhere between about 0.86 and 0.90 on test.

### Which cells are hard

Test recall per cell type (mean over 5 runs):

| Cell type | Recall |
|---|---|
| platelet | 0.99 |
| eosinophil | 0.97 |
| neutrophil | 0.93 |
| lymphocyte | 0.88 |
| erythroblast | 0.87 |
| basophil | 0.85 |
| immature granulocytes | 0.80 |
| monocyte | 0.76 |

The weakest are monocytes and immature granulocytes, which the network often mixes up with each other (see the confusion matrix in the notebook).

### Confidence flag

The network gives a probability for each class. If the highest one is at least the threshold, the answer is accepted. Otherwise it is sent for review.

| Threshold | Test images accepted | Correct among accepted |
|---|---|---|
| 0.9, fixed (picked on validation) | 63% (sd 3%) | 98.8% (sd 0.2%) |
| Rule on validation: lowest threshold with accuracy >= 0.99 | 60% (sd 6%) | 99.0% (sd 0.3%) |

Both numbers are the mean over 5 runs. Without the flag, overall test accuracy is lower, so the flag helps: the accepted images are much cleaner than the rest. The curves for validation and test follow each other closely, so the threshold chosen on validation carried over to test here.

## Limitations

- Small public dataset with clean, centred images. These are not stem cells and not live-cell imaging
- Not tested on images from another lab or microscope. Confidence on such images is untested and could be wrong
- Softmax confidence is not a guarantee that an answer is correct
- Only 5 runs and one train / validation / test split
- Images are shrunk to 32 x 32, so fine detail is lost. A bigger model or bigger images would probably do better
- This is a learning project, not a medical tool

## Run it

Open `blood_cell_classifier.ipynb`, click Open in Colab, then Run all (about 6 minutes on CPU). Or install the packages in `requirements.txt` and run it in Jupyter.

## Licence

MIT, see LICENSE.
