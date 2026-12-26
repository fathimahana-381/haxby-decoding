# Decoding visual categories from fMRI

A learning project: can a computer guess what a person was looking at (a face, a house, a cat, and so on) just from their fMRI brain scan?

**Version:** v0.1 · **Notebook:** `notebooks/02_decoder.ipynb` (data exploration in `notebooks/01_explore.ipynb`)

## About me
I'm a student learning computational neuroscience (through MIT's Introduction to the Human Brain, a deep learning course, and Neuromatch Academy). This is my first hands-on project. It uses a well-known public dataset and standard methods, so it is not new science. I built it to practise handling real data, testing fairly, and reporting results honestly.

## Question
Can the category of what a person is looking at be predicted from the pattern of activity in ventral temporal cortex? Which categories does a simple classifier confuse?

## Data
The public Haxby et al. (2001) fMRI dataset, loaded with [nilearn](https://nilearn.github.io). This repo uses **subject 2**:

- 12 runs
- 8 object categories (bottle, cat, chair, face, house, scissors, scrambledpix, shoe) plus rest
- 1,452 scans in total (864 after removing "rest")
- Main region: ventral temporal mask (464 voxels)

## Method
1. Keep only the voxels inside a mask, clean the signal (detrend, z-score within each run), and turn each scan into one row of numbers.
2. Train a linear SVM (C = 0.01) to guess the category.
3. Test with **leave-one-run-out cross-validation**: train on 11 runs, test on the held-out run, repeat 12 times. Splitting by run avoids leakage between neighbouring scans.
4. Compare with chance (1 in 8 = 0.125), a dummy baseline, and a permutation test (shuffled labels).

## Results (subject 2, ventral temporal cortex unless stated)

| Experiment | Accuracy | Chance | Notes |
| --- | --- | --- | --- |
| Baseline (always guess one category) | 0.125 | 0.125 | Dummy classifier, split by run |
| **Linear SVM, split by run** | **0.712** (std 0.065) | 0.125 | **Main result**, C = 0.01 |
| Linear SVM, random split | 0.819 | 0.125 | Inflated by leakage, not a fair test |
| Shuffled labels (20 shuffles) | mean 0.121, max 0.145 | 0.125 | p = 0.048 (smallest possible with 20 shuffles) |
| Logistic regression | 0.723 | 0.125 | Agrees with the SVM (difference within noise) |
| C sweep (0.0001 to 1) | 0.678 to 0.749 | 0.125 | Exploration only. The best value (0.749) was not used; the main result stays at the C I chose before looking (0.01) |
| Face vs house (2 categories) | 1.0 | 0.5 | Much easier question; each test fold has only 18 scans |

**By brain region** (same decoder, same settings):

| Region | Voxels | Accuracy |
| --- | --- | --- |
| Ventral temporal | 464 | 0.712 |
| Whole brain (own mask, see note) | 24,083 | 0.566 |
| House-responsive | 118 | 0.559 |
| Face-responsive | 30 | 0.347 |

Note: the dataset's own whole-brain mask file would not download correctly (it was a web page, not a real file), so I built a mask from the scan with `nilearn.masking.compute_epi_mask`. It is not the dataset's official mask.

**By category** (accuracy within the ventral temporal region): house 0.94, scrambledpix 0.83, cat 0.81, face 0.81, shoe 0.67, chair 0.64, bottle 0.55, scissors 0.44.

## What I found
- The decoder scored about **71%**, roughly 5.7 times chance (12.5%). None of the 20 shuffled-label runs came close (best 0.145).
- A random split scored higher (0.819) than the split by run (0.712). Neighbouring scans look almost identical, so a random split lets the model "cheat". The split-by-run number is the honest one.
- The four small objects (bottle, chair, scissors, shoe) were the hardest and were mostly confused with each other. Houses, faces, cats and scrambled pictures were easier.
- The ventral temporal region scored highest. The whole brain scored lower despite having about 50 times more voxels.
- Changing C moved the accuracy between 0.68 and 0.75, which is more than the noise (about 0.03), so the exact number depends somewhat on the choice of C.
- A second classifier (logistic regression) gave almost the same score as the SVM, so the result is not a quirk of one model.

## Limitations
- **One subject only** (subject 2), so I can't say these results hold for other people.
- The face and house masks were defined from this same experiment, so they are partly circular.
- My whole-brain mask is not the dataset's official one.
- The regions differ a lot in size, and C was not tuned for each, so the region comparison is not perfectly fair.
- C was not tuned on test data. I report the sweep as exploration only.
- Differences smaller than about 0.03 are within noise, and I did not run a permutation test for each region.

## How to run
Open `notebooks/02_decoder.ipynb` in Google Colab and choose **Runtime, then Restart session and run all**. It takes roughly 10 to 20 minutes. The notebook downloads the data (about 290 MB) each session. Random seeds are fixed, so the numbers should repeat.

## Figures
Saved in `figures/`: `leakage.png`, `permutation.png`, `C_values_accuracy.png`, `confusion_vt.png`, `per_category.png`, `regions.png`. All numbers are collected in `results.csv`.

## Status and next steps
Version v0.1 (December 2026). Next: repeat the analysis on more subjects, compare brain patterns with the layers of a pretrained image network (representational similarity analysis), and use nested cross-validation to tune C properly.

# How I made this
I did this project my self, as a learning exercise, and I used Claude (an AI assistant made by Anthropic) as a mentor throughout. Claude helped me plan the project, explained concepts, suggested code, helped me debug errors, and gave feedback on my notes and README. I ran all the code in Google Colab myself, checked the numbers against my own notebook output, and wrote my notes in my words. The choice of the project, the results, and the conclusions are mine, but the code structure and parts of the wording came with Claude's help.

## Credits
- Haxby, J. V., et al. (2001). Distributed and overlapping representations of faces and objects in ventral temporal cortex. *Science*, 293, 2425–2430.
- Data loading and masking with [nilearn](https://nilearn.github.io).
