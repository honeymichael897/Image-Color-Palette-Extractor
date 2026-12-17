# Image-Color-Palette-Extractor
# 🎨 Image Color Palette Extractor

## 📌 About the Project

Image Color Palette Extractor is a Python-based desktop application that extracts the most frequently occurring colors from an image.

The application uses image processing and color-matching techniques to identify colors and display their corresponding CSS3 color names.

It provides a simple graphical user interface (GUI) where users can select an image, view its color palette, copy the extracted color names, and clear the results.

## ✨ Features

- Select images in JPG, JPEG, and PNG formats.
- Extract the most frequently occurring colors from an image.
- Identify color names using the CSS3 color database.
- Display up to 15 unique color names.
- Copy extracted color names to the clipboard.
- Clear the displayed color list.
- Simple and user-friendly GUI.

## 🛠️ Technologies Used

- Python
- Tkinter – Graphical User Interface
- NumPy – Image color processing
- Pillow (PIL) – Image handling
- SciPy – KDTree for nearest color matching
- Webcolors – CSS3 color name identification

## 📂 Project Structure

```text
Image-Color-Palette-Extractor/
│
├── main.py
├── README.md
└── requirements.txt
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
https://github.com/honeymichael897/PROJ.git
```

### 2. Navigate to the project folder

```bash
cd Image-Color-Palette-Extractor
```

### 3. Install dependencies

```bash
pip install numpy pillow scipy webcolors
```

### 4. Run the application

```bash
python main.py
```

## 🚀 How to Use

1. Run the Python application.
2. Click on the **Select Image** button.
3. Choose an image from your computer.
4. The application extracts frequently occurring colors.
5. View the identified color names in the text area.
6. Click **Copy Text** to copy the results.
7. Click **Clear Text** to remove the displayed results.

## 🎯 Learning Outcomes

- Understanding Python GUI development using Tkinter.
- Working with image processing using Pillow.
- Using NumPy for numerical and array operations.
- Understanding nearest-neighbor search using KDTree.
- Learning color detection and matching techniques.
numpy
Pillow
scipy
webcolors

## 👨‍💻 Author

**Honey Michael**

## 📜 License

This project is created for educational and learning purposes.
