# JPG File Organizer

A command-line automation script built in Python as **Task 3** of the CodeAlpha Python Programming Internship.

It automates a small, repetitive job: moving all `.jpg` / `.jpeg` images from one folder into another folder.

## Features

- Finds every `.jpg` and `.jpeg` file in the source folder (also catches capitals like `.JPG`)
- Shows a preview of the files and asks for confirmation before moving anything
- Creates the destination folder if it doesn't exist (only after you confirm)
- Never overwrites: if a file with the same name already exists, the new one is renamed (`photo.jpg` becomes `photo_1.jpg`)
- Skips folders that happen to be named like images, and ignores other file types (`.png`, `.txt`, ...)
- Works with a destination on another drive, or inside the source folder
- If one file can't be moved (locked, no permission), it reports it and continues with the rest
- Prints a final report: files found, moved and failed
- Clean exit on Ctrl+C / Ctrl+D (no traceback)

## Concepts used

`os`, `shutil`, file handling, functions, loops, exception handling (`try/except`)

## How to run

You need Python 3.6 or newer.

```bash
python jpg_organizer.py
```

Then enter the source folder path and the destination folder path when asked.

> **Tip:** Test on a **copy** of your photos first. The script *moves* files, it does not copy them.

> **Note:** Only files directly inside the source folder are moved. Files inside sub-folders are not touched.

## Sample output

```
=======================================================
                JPG FILE ORGANIZER
=======================================================

This program moves JPG images into another folder.

Enter source folder path: C:\Users\me\photos
Enter destination folder path: C:\Users\me\photos\jpg_backup

=======================================================
                 FILE PREVIEW
=======================================================
Source folder     : C:\Users\me\photos
Destination folder: C:\Users\me\photos\jpg_backup

JPG files detected:
  1. a.jpg
  2. B.JPG
  3. c.jpeg
-------------------------------------------------------
Total files found: 3
=======================================================

Do you want to move these files? (yes/no): yes

Starting file organization...

[SUCCESS] a.jpg -> a_1.jpg
[SUCCESS] B.JPG -> B.JPG
[SUCCESS] c.jpeg -> c.jpeg

=======================================================
               ORGANIZATION REPORT
=======================================================
Total JPG files detected : 3
Successfully moved       : 3
Failed files             : 0
-------------------------------------------------------
Status: All files processed successfully!
=======================================================
```

(In this run, `a.jpg` was renamed because the destination already contained a file called `a.jpg`.)

## Project structure

```
CodeAlpha_TaskAutomation/
├── jpg_organizer.py
└── README.md
```

## Author

Built by Aditi Jadhav during the CodeAlpha Python Programming Internship.
