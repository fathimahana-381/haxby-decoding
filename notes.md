### Project notes

## 27-11-2026
Created the GitHub repo, set up a Colab notebook, and emailed recommender.

## 30-11-2026
# Haxby paper 
- What people were shown: faces, cats, five categories of man-made objects, and nonsense pictures
- What the scanner measured: the patterns of response in ventral temporal cortex for each viewed subjects
- Main claim in one sentence: representations of faces and objects in ventral temporal cortex are widely distributed and overlapping
- Figure 3 (what I think it shows): the comparison of averaged brain activity in the even & odd runs for the response to face, house and chair, shoes; And finally the mean response for all 4 objects
- One thing I didn't understand: naming each part across the ventral temporal cortex since each category produce different pattern of activity, the meaning for each color variations (the given scale)

# Steps
1. Load the data: brain scan + label
2. Mask: focus on the particular part (ventral temporal cortex)
3. Split by run: teach some runs & keep one run (as hidden) for exam
4. Train: teach with those some runs
5. Test: test with that one hidden run

## 01-12-2026
# Download the data
- Installed nilearn in Colab. Got a pip "ERROR" about pandas 3.1.2 vs google-colab, but nilearn imported fine, so I ignored it.
- Tried to mount Google Drive and got credential error (browser cookies). Skipped Drive instead and downloaded straight to Colab.
- Downloaded Haxby data for subject 2 (person number 2 of 6): about 290 MB, took about 13 seconds.
- Printed the three file paths.
/root/nilearn_data/haxby2001/subj2/bold.nii.gz
/root/nilearn_data/haxby2001/subj2/mask4_vt.nii.gz
/root/nilearn_data/haxby2001/subj2/labels.txt
seconds per scan: 2.5
- Confused about: nothing yet

## 02-12-2026
# Load the labels and count them
Before training this proves:
 1. Nothing is missing or odd. The counts match the plan.
 2. It's balanced. A robot can't win by favouring one category. (in this, each category has exactly 108) 
 3. Every run contains every category. So when you hide one run for the exam, the robot      is tested on all 8 categories.

From the output:
- 1,452 scans
- 12 runs (0 to 11)
- 8 categories(each has 108 scans per run) + rest (588 scans per run)

_What does a robot that always guesses the same thing score?_
With 'rest' included, always guessing 'rest' would be right 588 ÷ 1,452 ≈ 40% of the time, which looks good but means nothing. We remove 'rest', so the 8 categories are equal and always guessing one is right **1 in 8 = 12.5%** of the time. That's the "luck level" the real result has to beat.

## 03-12-2026
#  Look at the brain
- Drew the ventral temporal mask over an average brain image. It sits low and toward the back of the brain. Saved as figures/mask_vt.png.
- Voxel counts per mask:
  * ventral temporal: 464 (matches the nilearn example page)
  * face: 30
  * face (little): 09
  * house: 118
  * house (little): 48
- Face mask = brain area that responded more to face in this experiment.
  House mask = area that responded more to houses.
- Caution: These two masks were picked using this same experiment's data, so using them to "prove" faces and houses are decoded is partly circular.
- Confused about: nothing so far

## 04-12-2026
# Turn scans into a table
- Used NiftiMasker with the ventral temporal mask, per-run z-scoring and detrending
- X_all shape: 1452, 464
- After removing rest: X shape 864, 464
- A row: one scan
  A column: one voxel
- Y: The answer for each scan
  groups: run number (needed on Day 8)



