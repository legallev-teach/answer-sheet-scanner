# Answer Sheet Scanner

Mark multiple-choice answer sheets with your phone. Take a photo of each
student's sheet, and the scanner reads the shaded bubbles, marks them against
your answer key, and gives you everyone's results in one Word file.

Made by Mr. E. Evron Legall for Caribbean Union College Secondary School,
Arima, Trinidad and Tobago.

**Open it:** https://legallev-teach.github.io/answer-sheet-scanner/

## What it does

- Reads the CUC 30-question answer sheet (A–D) out of the box.
- Learns any other bubble sheet from one photo of a blank copy
  (for example a 60-question sheet, or A–E).
- Finds the sheet by its four corner brackets. If a sheet has no brackets,
  it finds the grid of bubbles instead, and if that fails you can place the
  corners by hand.
- Shows every scanned sheet with the marking drawn on top: blue for right,
  red for wrong, a dashed ring on the correct answer, and amber where it is
  unsure. Tap any bubble to correct it.
- Spots answers that a student has crossed out with an X.
- Lets you tap each student's name from the class list. The class list can be
  pasted, typed, or read from a photo of a typed list.
- Exports a Word file (scores, each wrong answer, item analysis with
  discrimination index, answer key), a spreadsheet file (.csv) and a text file.
- Saves a backup file so you can move your work to another device.

## Privacy

Everything happens inside your phone's browser. Photos of answer sheets and
students' results are never uploaded anywhere. They are saved in the browser
on the device you use, so save a backup file after each marking session.

The only time the page uses the internet after opening is the first time you
read a class list from a photo: it then downloads the free Tesseract text
reader (about 3 MB).

## How to use

Open the page and tap **Help** for the full illustrated guide. In short:

1. **Key:** name the exam, type the answer key (e.g. `BADCC ABDCA ...`) and
   add the class list.
2. **Scan:** photograph each sheet flat on a desk with all four corners
   showing. Check the marking, tap the student's name, then **Save & next**.
3. **Results:** read the scores and item analysis, and download the Word file.

## Files

- `index.html` – the whole app in one file. There is nothing to install.

## Credits

Text reading for class lists uses [Tesseract.js](https://github.com/naptha/tesseract.js)
(Apache 2.0), loaded only when that feature is used.