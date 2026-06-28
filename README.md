# Automatic File Organizer

A Python-based automation tool that organizes files in a folder by automatically categorizing them according to their file extensions. The program reduces manual effort by sorting files into appropriate folders such as Images, Videos, Documents, Music, and Others.

## Features

- Automatically scans a selected folder
- Categorizes files based on extensions
- Creates folders automatically if they do not exist
- Moves files into appropriate categories
- Handles unknown file types using an "Others" folder
- Simple command-line interface

## Technologies Used

- Python
- os module
- shutil module

## File Categories

The program currently supports:

| Category | File Types |
|----------|------------|
| Images | JPG, JPEG, PNG, GIF |
| Videos | MP4, MKV, AVI |
| Documents | PDF, DOCX, TXT |
| Music | MP3, WAV |
| Others | Unsupported file types |

## How to Run

1. Install Python on your system.

2. Clone the repository:

```bash
git clone https://github.com/NavyaYadav25/automatic-file-organizer.git
```

3. Navigate to the project folder:

```bash
cd automatic-file-organizer
```

4. Run the program:

```bash
python file_organizer.py
```

5. Enter the folder path you want to organize.

## Example

Before running:

```
Downloads/
├── image.png
├── movie.mp4
├── notes.pdf
├── song.mp3
```

After running:

```
Downloads/
├── Images/
│   └── image.png
├── Videos/
│   └── movie.mp4
├── Documents/
│   └── notes.pdf
└── Music/
    └── song.mp3
```

## Future Improvements

- Add GUI interface
- Support more file extensions
- Add duplicate file detection
- Add undo functionality
- Provide detailed activity logs

## Author

**Navya Yadav**
