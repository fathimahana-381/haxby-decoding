# Haxby Decoding

A learning project: can a computer guess what a person was looking at
(a face, a house, a cat, and so on) just from their fMRI brain scan?

## Question
Which visual categories can be decoded from activity in ventral temporal
cortex, and which ones does the classifier confuse?

## Data
The public Haxby et al. (2001) fMRI dataset, loaded through
[nilearn](https://nilearn.github.io/). 8 object categories, 12 runs per subject.

## Plan
- Load and explore the data
- Train a simple classifier (linear SVM) with leave-one-run-out cross-validation
- Check results against chance level (12.5%)
- Compare brain regions and subjects

## Status
Just started (November 2026). Results will be added here.

## About me
I'm a student learning computational neuroscience (through MIT Introduction to the
Human Brain, deep learning, Neuromatch Academy) and building this as my
first hands-on project.
