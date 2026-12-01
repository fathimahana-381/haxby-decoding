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


