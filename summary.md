# Decoding what a person is looking at from their brain
*A learning project by me, using a public fMRI data set. Version1.0, December 2026.*

## What is project about?
When you look at something, like a face or a house, your brain becomes active in a certain pattern.
An fMRI scanner records this activity as a big list of numbers.
My question was simple: **if I only give a computer these numbers, can it guess what the person was looking at?**

This is called "decoding". It is a well-know idea in neuroscience, so I'm not claiming anything.
I did this project to learn how to work with real brain data, how to test a result fairly, and how to report it honestly.

## The data
I used the public dataset from Haxby et al. (2001), loaded with a Python package called nilearn.
I used **one person only (subject 2)**.
In the experiment, this person looked at pictures from 8 categories: bottle, cat, chair, face, house, scissors, shoe, and scrambled pictures (random noise images).
There were 12 runs. After removing the "rest" scans, I had 864 scans, which is 108 for each category.

My main brain region was the **ventral temporal cortex**, an area at the bottom of the brain that known to respond to visual objects.
My mask 464 voxels (a voxel is a tiny 3D pixel of the brain).

## What I did (in simple steps)
1. I turned each scan into one row of numbers (cleaned and standardised within each run).
2. I trained a simple classifier (a linear SVM) to guess the category.
3. I tested it on a **run it had never seen**. I trained on 11 runs and tested on the 12th, and repeated this 12 times. I did it this way because neighbouring scans look almost the same, so a random split would let the computer "cheat".
4. I compared the result with chance (1 out of 8 = 0.125), with a dummy baseline, and with a test where I shuffled the labels.

## Main result
The classifier guessed the right category **71% of the time (0.712, std 0.065)**. Pure luck would give 12.5%, so that is about 5.7 times better than chance.

To check this wasn't a fluke, I shuffled the labels 20 times and run the same test.
The shuffled results stayed near chance (mean 0.121, highest 0.145), and the real result was far above all of them (Figure 3).
With 20 shuffles, the smallest possible p-value is 0.048, which is what I got.

![Real accuracy vs shuffled labels](figures/figure3_permutation.png)

*Figure 3: The real accuracy (0.712) is far above all 20 shuffled-label results (highest 0.145).*

## Which category were easy and which were hard?
This is what I see in the confusion matrix (Figure 2):
- **Easiest:** house (0.94), scrambled pictures (0.83), cat (0.81) and face (0.81).
- **Hardest:** scissors (0.44) and bottle (0.55). Shoe (0.67) and chair (0.64) were n the middle.
- The four small objects (bottle, chair, scissors, shoe) were mostly confused **with each other**. For example, scissors were guessed as bottle, chair or shoe about 40% of the time in total.

My guess (I have **not** tested this) is that houses and faces drive very different brain patterns from small objects, while bottles, scissors and shoes are similar to each other in shape.
I also don't know why scrambled pictures were decoded so well. My guess is that they look very different from real objects, so the decision may be easier than it seem.

![Confusion matrix] (figures/figure2_confusion.png)

*Figure 2: House, scrambled pictures, cat and face were decoded best. Bottle, scissors, chair and shoe were mastly confused with each other.*

## Which brain region was best?
![Accuracy by region](figures/figure1_regions.png)

*Figure 1: The ventral temporal region scored highest (0.712), higher than the whole brain (0.57), even though the whole brain has about 50 times more voxels. Chance is 0.125.*

| Region | Voxels | Accuracy |
| --- | --- | --- |
| Ventral temporal | 464 | 0.712 |
| Whole brain (my own mask) | 24,083 | 0.566 |
| House-responsive | 118 | 0.559 |
| Face-responsive | 30 | 0.347 |

I expected the ventral temporal region to do well, because Nancy Kanwisher's lectures describe this area as important for recognizing faces, places and objects.
More voxels did not help the whole brain, and my guess is that many of those voxels only add noise.
The face region did worst, and my guess is that this is because it has only 30 voxels, so there is very little information to use.

## Other checks
- **Random split vs Split by run:** a random split gave a higher score (0.819) than splitting by run (0.712). That extra 0.107 is leakage, so the split-by-run number is the honest one.
- **A second classifier:** logistic regression gave 0.732, which is almost the same as the SVM (0.712), so the result is not a quirk of one model.
- **The setting C:** I tried several values of C and got scores between 0.678 and 0.749. I did this only as exploration. My main result keeps the C I choose before looking (0.01), and I did not pick the best-looking one.

## What would convince me my result is wrong?
- If the shuffled-label scores came close to 0.71
- If the result disappeared when I tried another subject
- If I found that scans from the same run were in both the training and test parts

## Limitations
- **One subject only.** I can't say anything about people in general.
- **One scanning session.** All 12 runs came from the same session, so the test runs are not as independent as a new day would be.
- **Circular masks.** The face and house masks were defined from the same experiment.
- **No nested cross-validation.** I did not tune settings on a separate validation set, so the C sweep is only exploration.
- **Two linear classifiers only.** (SVM and logistic regression).
- **Two own whole-brain mask.** The dataset's mask file did not download correctly, so I built onw with 'compute_epi_mask'. It is not the official mask.
- **Region sizes differ a lot** (30 to 24,083 voxels), so the region comparison is not perfectly fair.
- **Small differences are noise.** Differences below about 0.03 should not be trusted.

## How I made this
I used Claude (an AI assistant) as a mentor for planning, explanations, debugging and feedback. I run all the code my self on Google Colab, checked the numbers against my own output, and wrote notes.

## What I would do nest
- Repeat this on more subjects
- Use nested cross-validation on tune C properly
- Compare the brain patterns with a [retrained image neural network

## Files in this repo
- `notebooks/02_decoder.ipynb`: the main notebook (Google Colab).
- `results.csv`: all my numbers in one table.
- `figures/`: the three main figures above, plus extra ones.
- `README.md` and `notes.md`: project overview and my daily notes.
