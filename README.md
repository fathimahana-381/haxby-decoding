# About me
I'm a student learning computational neuroscience (through MIT Introduction to the
Human Brain, deep learning, Neuromatch Academy) and building this as my
first hands-on project.

## Haxby Decoding
A learning project: can a computer guess what a person was looking at
(a face, a house, a cat, and so on) just from their fMRI brain scan?

### Question
Which visual categories can be decoded from activity in ventral temporal
cortex, and which ones does the classifier confuse?

### Data
The public Haxby et al. (2001) fMRI dataset, loaded through
[nilearn](https://nilearn.github.io/). 8 object categories, 12 runs per subject.

### Plan
- Load and explore the data
- Train a simple classifier (linear SVM) with leave-one-run-out cross-validation
- Check results against chance level (12.5%)
- Compare brain regions and subjects

### Status
Just started (November 2026). Results will be added here.


## Decoding visual categories from fMRI
### Question
Can the category of what a person looking at (face, house, cat, and so on) be predicted from the pattern of brain activity in ventral temporal cortex? Which categories does a simple classifier confuse?

### Data
The public Haxby (2001) fMRI dataset, loaded with nilearn. 
This repo uses subject 2: 
- 12 runs
- 8 object categories (bottle, cat, chair, face, house, scissors, scrambledpix, shoe) + rest
- 1,452 scans in total
I use the ventral temporal mask (464 voxels)

 ### Status
 Work in progress.
 So far:
 - data loaded
 - labels checked
 - brain mask visualized
 - scans turned into a table (864 scans x 464 voxels)
Notebook: notebooks/01_explore.ipynb

## Results so far (Subject 2, ventral temporal cortex, 8 categories)










