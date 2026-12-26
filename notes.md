# Project notes

## Day 01
Created the GitHub repo, set up a Colab notebook, and emailed recommender.

## Day 02 : Haxby paper 
### What people were shown: 
faces, cats, five categories of man-made objects, and nonsense pictures

### What the scanner measured: 
The patterns of response in ventral temporal cortex for each viewed subjects

### Main claim in one sentence: 
Representations of faces and objects in ventral temporal cortex are widely distributed and overlapping

### Figure 3 (what I think it shows): 
The comparison of averaged brain activity in the even & odd runs for the response to face, house and chair, shoes; And finally the mean response for all 4 objects

### One thing I didn't understand: 
Naming each part across the ventral temporal cortex since each category produce different pattern of activity, the meaning for each color variations (the given scale)

### Steps
1. Load the data: brain scan + label
2. Mask: focus on the particular part (ventral temporal cortex)
3. Split by run: teach some runs & keep one run (as hidden) for exam
4. Train: teach with those some runs
5. Test: test with that one hidden run

## Day 03 : Download the data
- Installed nilearn in Colab. Got a pip "ERROR" about pandas 3.1.2 vs google-colab, but nilearn imported fine, so I ignored it.
- Tried to mount Google Drive and got credential error (browser cookies). Skipped Drive instead and downloaded straight to Colab.
- Downloaded Haxby data for subject 2 (person number 2 of 6): about 290 MB, took about 13 seconds.
- Printed the three file paths.
/root/nilearn_data/haxby2001/subj2/bold.nii.gz
/root/nilearn_data/haxby2001/subj2/mask4_vt.nii.gz
/root/nilearn_data/haxby2001/subj2/labels.txt
seconds per scan: 2.5
- Confused about: nothing yet

## Day 04 : Load the labels and count them
### Before training this proves:
 1. Nothing is missing or odd. The counts match the plan.
 2. It's balanced. A robot can't win by favouring one category. (in this, each category has exactly 108) 
 3. Every run contains every category. So when you hide one run for the exam, the robot is tested on all 8 categories.

### From the output:
- 1,452 scans
- 12 runs (0 to 11)
- 8 categories(each has 108 scans per run) + rest (588 scans per run)

_What does a robot that always guesses the same thing score?_
With 'rest' included, always guessing 'rest' would be right 588 ÷ 1,452 ≈ 40% of the time, which looks good but means nothing. We remove 'rest', so the 8 categories are equal and always guessing one is right **1 in 8 = 12.5%** of the time. That's the "luck level" the real result has to beat.

## Day 05: Look at the brain
- Drew the ventral temporal mask over an average brain image. It sits low and toward the back of the brain. Saved as figures/mask_vt.png.
### Voxel counts per mask:
  * ventral temporal: 464 (matches the nilearn example page)
  * face: 30
  * face (little): 09
  * house: 118
  * house (little): 48
- Face mask = brain area that responded more to face in this experiment.
  House mask = area that responded more to houses.
  
- Caution: These two masks were picked using this same experiment's data, so using them to "prove" faces and houses are decoded is partly circular.
  
- Confused about: nothing so far

## Day 06,07 : Turn scans into a table
- Used NiftiMasker with the ventral temporal mask, per-run z-scoring and detrending
- X_all shape: 1452, 464
- After removing rest: X shape 864, 464
- A row: one scan
  A column: one voxel
- Y: The answer for each scan
  groups: run number (needed on Day 8)

## Day 08 : Split by run
- 12 folds.
  Each: train on 11 runs (792 scans), test on 1 run (72 scans)
- Printed output mached
### Why random shuffle is unfair: 
The time-interval between 2 scans are too short. So both scans are almost identical. In a random shuffle the test scan would pass training by recognizing those copies. By hiding the whole run, all the (almost) matching scans are hidden too. Then the robot has to recognize the category pattern in order to pass the test; which shows the test measures real learning.

## Day 09 : Baseline
- Dummy classifier (always guesses one category): baseline = 0.125
- Expected chance = 1/8 = 0.125 
### Why: 
After removing "rest" there are 8 categories, and in the study pile each category appears equally often (99 times), so there is no single most common one. The dummy ignores the brain data and just picks one category and guesses it every single time. In each exam run there are 72 scans (9 per category), so it is right on 9 out of 72 = 1 in 8 = 0.125 (12.5%)
### Result: 
baseline = 0.125.
My real decoder has to beat this to show it learned something.

## Day 10 : First real decoder
### What I did :
Trained my first real decoder to guess what category a person was looking at (face, house, cat, bottle, scissors, shoe, chair, or a scrambled picture), using only their bran scan. 
Used a Linear Support Vector Machine(LinearSVM with C=0.01), a simple model that draws straight boundaries between categories. The data comes from subject 2 of the Haxby dataset, and I only used the 464 voxels in the ventral temporal cortex mask.

### How  tested it fairly :
Split the data by run. There are 12 runs, so trained the model on 11 runs and tested it on the 1 run it had never seen, then repeated this 12 times so every run was the test once.
This matters because scans taken seconds apart look almost the same, and a random split would let the model cheat.

### Results :
The 12 scores (one per test run) were - 0.72 0.64 0.65 0.71 0.76 0.79 0.71 0.62 0.86 0.68 0.72 0.67

Mean accuracy: 0.712 (about 71%)
Standard deviation: 0.065 (the scores moved around by about 6 points)
Chance level: 0.125 (12.5%), because there are 8 categories
Lowest score: 0.62 (run 7); Highest score: 0.86 (run 8)

### What this means :
The model got about 71% of the test scans right, which is almost 6 times better than guessing (0.712/0.125 = 5.7). It beat the Day 9 baseline n all 12 test runs, so this isn't one lucky run. It's also not near 12.5% or above 95%, so there isn't an obvious bug or cheating.

### What I can't say yet :
Haven't shown this is statistically significant. (Do a permutation test)
This is only one person. (Try it on other subjects)
Haven't tuned anything. Since these are the first-try results, keeping them as they are.

- Didn't get a "failed to converge" warning.
- Confused about - Need an explanation on numbers and runs

## Day 11 : Identifying the leakage
### What I did :
Ran the same decoder (LinearSVC, C=0.01) on the same data in two different ways to see how much the way I split the data change the score.
1. The wrong way: A random split. Mixed up all the scans, cut then into 5 piles
   (shuffled, with the categories balanced), and trained on 4 piles while testing on 1,
   five times.
2. The right way: A split by run, as on Day 10. Trained on 11 runs and tested on the 1
   run the model had never seen, 12 times.

### My results :
* Random split (5-fold, shuffled): 0.819
* Split by run (12-fold): 0.712
* Chance level: 0.125
* Difference: 0.097; The random split came out higher than the split by run

### Why this happens :
Scans taken a few seconds apart look almost identical, because the person is looking at the same category for a short stretch of time. With a random split, some of those near-copies land in the study pile and some in the test pile. The model can then recognize a copy it has already seen instead of learning what the category looks like, so the score looks better than it really is. Splitting by run keeps all the copies from one run together, so the model is tested on scans it has truly never seen. This is the reason for trusting 0.712 and not the random-split number.

### What I'm taking from this :
Split the data can change the accuracy a lot, so throughout this project I'll split by run and report the split-by-run number.

- Figure saved as figures/leakage.png

## Day 12 : Permutation test (Is my result just luck?)
### What I did :
Wanted to check that 71% accuracy wasn't just luck. So ran a permutation test.
Shuffled the answers (the category labels) inside each run, which breaks the link between the brain scan and what the person was actually looking at.
Then ran the same model and the same split-by-run test on the shuffled answers.
Repeated this 20 times to see what scores pure luck can produce.

### What I got :
Real score - 0.712
Shuffled scores, average - 0.121 (expected about 0.125)
Shuffled scores, highest - 0.145
p-value - 0.047619047619047616 (0.0476)

### What this means :
Luck alone never came close to my real score. The best shuffled attempt got 0.145, and my real score was 0.712. 
In the histogram, the shuffled scores are bunched near 0.125 and my real score is far to the right. So I don't think the 71% is just luck.

### Things I should be careful about :
The smallest p-value I can get with 20 shuffles is 0.048. My p-value hit that limit,
which means none of the 20 shuffles beat my real score. To report a smaller p-value, I would need more shuffles (100 would give about 0.0099)
This only shows my result is above chance for this one person (subject 2). It
doesn't show the result for other people.
It also doesn't show which part of the brain pattern the model is using.

### Figure :
figures/permutation.png - histogram of shuffled scores with my real score as a red line [saved]

## Day 13 : Does the setting C matter?
### What I did?
C is a setting of the SVM(Support Vector Mechanism) the controls how strict it is while learning.
A small C is gentle & a large C is strict.
For the main result used C = 0.01, which chose on Day 10 before setting anything. But to see how much the accuracy changes If the model use a different C, re-ran the same decoder (same split by run) with 5 values: 0.0001, 0.001, 0.01, 0.1, and 1

### What I got 
|   C    |    mean accuracy   |
| ------ | ------------------ |
| 0.0001 |        0.705       |
| 0.001  |        0.749       |
|  0.01  | 0.712(matches D-10)|
|  0.1   |        0.678       |
|   1    |        0.678       |

Chance level is 0.125

### What level is 0.125
All 2 values are far above chance, so the main finding doesn't depend on C.
The exact accuracy does change a bit, by about 0.07 from the lowest (0.678) to the highest (0.749). It was highest at C = 0.001 and lower when C was very small or large, which fits the idea that a model that is too gentle can underlearn and one that is too strict can overfit.
C = 0.01 and C = 1 gave exactly the same score, which probably means the model had already fitted the training data as tightly as it could.
The difference between 0.001 and my main result (0.749-0.712=0.037) is only a bit bigger than the noise expected, so I don't want to read too much into it.

### Being honest about this
The best score here was 0.794 at 0.001. But still keeping C = 0.01 (0.712) as the main result.
If I picked the best C now, I'd be choosing it using the same test runs I'm scoring on, which would make my number a bit too optimistic. So this is exploration only, and I did not tune C on test data.
A proper way to tune it (nested cross-validation) is something I might try later.

- None of the C value give a "failed to converge" warning.

## Day 14 : Checkpoint
- Restarted and ran the whole decoder notebook from the top. No errors so far.
- Numbers matched my earlier notes
- Added a results table to the README
- Committed notebook, figures and README to GitHub
- Recommender status: Done
- Confused me most so far:
  1. Need more practice with technical terms and their usage (not particularly in this project but the overall implementation about them)

## Day 15 : Confusion Matrix
### What I did
71.2% isn't just luck (checked that with the permutation test), but one number doesn't tell which categories the robot gets right and which it mixes up.
So made a confusion matrix. For every scan, collected the robot's guess. Each guess came from a model that never saw that scan's run. Then drew a grid of true category against guessed category.
- Data: Haxby dataset, subject 2
- Mask: ventral temporal cortex (464 voxels)
- Model: linear SVM (C = 0.01), Split by run

### What I saw
- Easiest category: house (0.94)
- Hardest category: scissors (0.44). That's still about 3.5 times chance (0.125)
- Biggest mix-ups: chair guessed as scissors (0.18) and bottle guessed as scissors (0.18). Close behind were shoe guessed as bottle (0.17), bottle guessed as shoe (0.16) and scissors guessed as shoe (0.15).
- The four small objects (bottle 0.55, chair 0.64, scissors 0.44, shoe 0.67) had the lowest scores. Their mistakes mostly landed on each other.
- Scrambledpix (0.83), cat and face (0.81) came out the same.
- The overall accuracy from the check line was about 0.712, the same as Day 10
- Some boxes show 0. That means non of that category's 108 scans were ever guessed as that column.
  Ex: the house row has five 0s, so no house scan was called a bottle, chair, face, scissors or shoe. A box showing 0.0093 means exactly 1 scan.

### What I think it means
My guesses-
- Scissors could be the hardest because they're thin and look different from picture to picture, and the robot may mx them up with other small objects. The scissors row also has mistakes spread across almost every column, so the robot doesn't seem to have a clear scissor patterns.
 This matches what I expected before looking.
- House might be the easiest because it's a place and not a single object, and the brain may treat places differently. I'm still not sure about this.
- I was surprised that scrambled pictures (which aren't real objects) were decoded as well as faces and cats. Maybe they look very different from everything else. And this is onlh a guess.

### What I'm not sure about
- This is only one person (subject 2). Another person's matrix might look different, so can't say this holds for everyone.
- Each category has only 108 scans, so box is only accurate to about 0.04. The mix-ups of 0.15 to 0.18 are well above the background (most boxes are below 0.06), but can't say which of them is truly the biggest, since they're so close. The same goes for scrambledpix (0.83) against cat and face (0.81).
- I don't know yet whether the mix-ups happen because the objects look alike or because of something else.

### quick scientific takeaways
- Decoding ≠ Causation (Reading Thoughts ≠ Making Thoughts Happen) : Just because LinearSVC robot can read a brain scan and guess "face" with 71.2% accuracy doesn't mean those 464 voxels cause the person to see a face. Decoding tells you **information is present** in a brain area, not what _causes_ the behavior.
- Distributed Coding (Patterns Across the Crowd, Not One "Face Spot") : Information isn't locked inside a single tiny "face cube" or "chair cube". Instead, it is spread out across **overlapping patterns** of many voxel working together (just like Haxby et al. 2001 showed).
- Low-Level Visual Features (Shapes & Edges Matter too) : The classifier doesn't just read deep, fancy "meaning" or object names—it also picks up basic visual ingredients like **edges, brightness/contrast, textures, and where thing sit in space**.
That's why even scrambledpix still gets decoded around 83% of the time. A robot can tell a choppy, high-contrast pattern apart from a smooth pattern even when there's no real object to recognize.

## Day 16 : Accuracy per category
### What I did
The confusion matrix is a grid with 64 boxes, which is hard to scan. So took the diagonal of the grid (how often the model guessed each category correctly), which gives one number per category, and drew them as a bar chart, sorted from hardest to easiest. Added a dashed line at chance (0.125). This is the same information as Day 15, just easier to compare at a glance.
- Data: Haxby dataset, subject 2
- Mask: ventral temporal cortex (464 voxels)
- Model: linear SVM (C = 0.01), split by run

### What I saw
- The easiest category (longest bar): house (0.94)
- the hardest category (shortest bar): scissors (0.44)
  This is about 3.5 times higher than the chance (0.125), so even the shortest bar is far from guessing.
- the bars fall into 2 groups.
  1. the 4 small man-made objects (scissors-0.44, bottle-0.55, chair-0.64, shoe-0.67) with shorter bars
  2. others (cat-0.81, face-0.81, scrambledpix-0.83, house-0.94) with longer bars
- There's a clear gap between the groups (0.67 to 0.81)
- Cat, face and scrambledpix (0.81 to 0.83) are about the same
- The average of the 8 bars is about 0.71. This matches the 0.712 from Day 10. That's expected, because every category has the same number of scans (108).

### What I think it means
These are guesses.
- The four man-made objects might have lower accuracy because their brain patterns look similar to each other, so the model mixes them up. This fits the confusion matrix from Day 15, where their mistakes mostly landed on each other. All four of them are in the lower group, so my idea fits that, but it doesn't prove it
- The longest bars (house, scrambledpx, cats, face) are very different kinds of pictures from each other (a place, a scrambled image, an animal, a face), so their brain patterns may be easier to tell apart.

### What I'm not sure about
- Each category only has 108 scans, so each bar is only accurate to about
  plus or minus 0.04. That means I shouldn't call cat, face and
  scrambledpix different from each other. The gap between the two groups is
  much bigger than that, so I think it's real.
- This is only subject 2. I don't know yet if other people look the same.
  Every brain is a bit different, so the exact numbers may change, but I
  can't say how much. I'll check with other subjects on Days 19 and 20.
- I'm not sure why the man-made objects are harder. Their patterns might
  look alike, but I haven't tested that.

### Figure
figures/per_category.png [saved]

## Day 17 : Comparing brain regions
### What I did
Wanted to see which part of the brain gives the robot the most information about the category. So, ran the same decoder with four different masks (stencils) and compared the scores.
- Same for all four: Haxby subject 2, linear SVM (C=0.01), split by run (12 tries), 8 categories
- Different: Only the mask
- Masks: ventral temporal, face-responsive, house-responsive, whole brain

The dataset's own whole-brain mask file wouldn't load (it was a 7 KB web page, not a real mask, even after downloading again). So I built a whole-brain mask automatically from the scan with compute_epi_mask. It is not the dataset's official mask.

### What I saw
|          Region        | Voxels | Accuracy |
| ---------------------- | ------ | -------- |
|    Ventral temporal    |   464  |   0.712  |
|     Face-responsive    |   30   |   0.374  |
|    House-responsive    |   118  |   0.559  |
| Whole-brain (own mask) | 24,083 |   0.566  |

- Chance is 0.125, and all four are above it.
- Ventral temporal scored highest. The gap to the others is 0.15 or more.
- Whole brain (0.566) and house-responsive (0.599) are about the same.
- The face-responsive mask has only 30 voxels and the lowest score (0.347), which is still about 2.8 times chance.

### What I think it means
These are guesses.
- Ventral temporal being the best fits what I learned from Kanwisher's lectures, that this part of the brain deals with object categories.
- The whole brain has about 50 times more voxels but scored lower. Maybe most of these voxels are just noise for this task, and robot only has 864 scans to learn from, so the useful signal gets lost.
- The face mask might score low just because it only has 30 voxels, not because face areas matter less.
- Even the small masks decoded all 8 categories well above chance. That fits the idea from the Haxby paper that category information is spread out over many voxels, but I can't prove that from this.

### What I'm not sure about
- The face and house masks were picked using this same experiment, so they are partly circular. I can't say they prove anything on their own.
- The regions have very different sizes, so the comparison isn't fully fair. I also used the same C (0.01) for all of them without tuning it.
- Differences smaller than about 0.03 could be noise, and I haven't run a permutation test for each region.
- My whole0bran mask isn't the official one, so another mask might give a different score.
- This is only one person (subject 2)

## Day 18 : Second Classifier
### What I did
1. Second robot: Re-ran the decoder with logistic regression instead of the SVM. Everything else was the same: Haxby subject 2, ventral temporal mask, split by run, the same exam.
2. Face vs. house: Used the face and house scans and asked a simpler question: Was this scan a face or a house? I used the SVM, and the chance level here is 0.5, not 0.125

### What I saw
- second robot: logistic regression average = 0.723, SVM average = 0.712.
  The difference is 0.011, which is smaller than the noise (about 0.03), so I'd call them the same.
- face vs house: The average = 1.0, with chance at 0.5.
- Fold scores for face vs. house: all 1.0
- Shuffled-label check for face vs house: 0.468 

### What I think it means 
These are guesses.
- I was surprised that two different robots gave almost the same answer. But both linear, which means both draw straight boundaries, so on the same data with the same split I should expect similar results. This suggests my 71% isn't just a quirk of the SVM. But it isn't independent proof, because it's the same data and the same split.
- Face vs house at 1.0 fits my Day 15 grid, where only 1 of 108 face scans was called a house and no house scan was called a face.
- I can't compare 1.0 with 0.712. The face-vs-house question is much easier (2 choices, chance 0.5) than the 8-way question (chance 0.125).
- Faces and houses might be easy to separate because the ventral temporal region has areas that respond to each one (the face and house areas n Figure 1 of the Haxby paper). But it could also be because the pictures just look very different. I don't know which.

### What I'm not sure about
- C = 0.01 doesn't mean the same strictness for both robots, and I didn't tune either one
- A perfect score is rare, so I doubled-checked it with the fold scores and a shuffled-label test.
- Each exam in the face-vs-house test only has 18 scans (9 faces and 9 houses), so the score of a single fold can jump around a lot.
- This is only one person (subject 2) and only the ventral temporal mask.

## Day 19, 20 & 21: Checkpoint and freeze

### What I did
- Cleaned up the decoder notebook so that it runs from the top without missing anything, and froze the results.
- Added a seed (np.random.seed(0) & random_state=0 for the SVM), put the cells in a clear order, added a text note above each cell, and fixed typos.
- Added the Day 18 cells (logistic regression, face vs house) and a regions chart. Then used Restart and run all to check everythign works from scrach.

### What I found while checking
- The permutation test cell was missing from my notebook, even though I saved the picture on GitHub earlier. I couldn't find old cell, so I added it again. The numbers matched my earlier ones (shuffled mean 0.121, max 0.145, p=0.0476), so it's the same experiment.
- The dataset's whole-brain mask file was broken (a 7 KB page, not a real mask), so I built my own mask. I wrote this in the notebook and the README.
- Found some typos and fixed them up.

### Results (frozen)
- Baseline 0.125 (chance)
- Linear SVM, split by run: 0.712 (std 0.065), about 5.7 time chance
- Random split: 0.819, which is higher because of leackage
- Shuffled labels: mean 0.121, max 0.145, p=0.048
- Logistic regression: 0.723
- C sweep: 0.678 to 0.749 (exploration, main result stays at C=0.01)
- Face vs house: 1.0 (chance 0.5)
- Regions: ventral temporal 0.712, whole brain (own mask) 0.566, house-responsive 0.599, face-responsive 0.347
- Shuffled-label check for face vs house: 0.468

### Notes
1. What worked: splitting by run, with a baseline and permutation test, made my 71% result something I can trust.
2. What failed: the dataset's whole-brain mask file was broken, so I had to build my own, and I also lost my permutation cell and had to redo it.
3. What surprised me: logistic regression and the SVM gave almost the same score, scrambled pictures were decoded about as well as faces and cats, and the whole brain did worse than the ventral temporal region even though it has about 50 times more voxels.
4. What I would do next: finish the one-page summary and my application, then try more subjects and compare the brain patterns with a neural network.
5. What I don't understand yet: why scissors were the hardest category, whether face vs house is decoded from the category itself or just because the pictures look very different, and how to tune C properly without peeking at the test data.

### Confused about
- need clarification on importing the own data.

#### NOTE:
I used Claude for guidance on this project. Where it gave me code, wording;  tried to understand it before using it.
