# Start here: Task 2, Loom Fault Classifier from Vibration Data

This is all you need for your certificate. `README.md` describes the full version. It is optional, for those who want to do more.

## Steps

1. **Open the notebook.** Open starter/loom_vibration_starter.ipynb in Google Colab. Upload loom_recordings_sep2026.csv and the wav folder.
2. **Look at the labels.** Count how often each technician_label appears. The same fault is sometimes spelled in different ways. Give each fault one name.
3. **Turn sound into numbers.** For each recording, work out three numbers: the average strength (RMS), the highest peak, and peak divided by RMS.
4. **Train a model.** Use a RandomForestClassifier from scikit-learn. Train on 80% of the recordings and test on 20%.
5. **Read the result.** Show the accuracy and the confusion matrix. Which two faults does the model mix up?
6. **Write what you learned.** In 5 to 8 sentences: how good is the model, and would you trust it in a factory?

## What you submit

- A link to your Colab notebook, with the results visible

Write this title at the top of your work: **Task 2: Loom Fault Classifier from Vibration Data**

Paste one link that opens without signing in into Task 2 on your Torodo dashboard. More links go into the note for your reviewer.

## What your reviewer looks for

- Each fault has one name.
- The accuracy comes from recordings the model has not seen.
- Your text names the two faults that are mixed up.
