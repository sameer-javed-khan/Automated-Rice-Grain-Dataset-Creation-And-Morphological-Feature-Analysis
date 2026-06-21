# Automated Rice Grain Dataset Creation and Morphological Feature Analysis

## Overview

This project automates the creation of a rice grain dataset and performs morphological feature analysis on individual rice grains using computer vision techniques.

The system processes images containing multiple rice grains, automatically detects and segments each grain, aligns grains to a consistent orientation, extracts morphological measurements, and generates a structured dataset containing grain characteristics.

A custom rice grain image dataset was created by the author specifically for this project.

---

## Features

- Automatic rice grain detection and segmentation
- Noise removal and image preprocessing
- Grain orientation correction
- Morphological feature extraction
- Measurement calibration using a reference object
- Individual grain image generation
- Metadata generation in CSV format
- Rice variety labeling support

---

## Project Workflow

1. Load rice grain images from the dataset folder.
2. Convert images to grayscale.
3. Apply Otsu thresholding for segmentation.
4. Remove noise and small artifacts.
5. Identify connected grain regions.
6. Detect the reference object for scale calibration.
7. Extract each grain individually.
8. Rotate grains to a vertical orientation.
9. Measure grain dimensions.
10. Compute average grain color.
11. Save processed grain images.
12. Generate a metadata CSV file.

---

## Project Structure

```text
Automated-Rice-Grain-Dataset-Creation-And-Morphological-Feature-Analysis
│
├── src
│   └── main.py
│
├── dataset
│   └── sample_images
│
├── processed_grains
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Extracted Features

For each rice grain, the following information is generated:

| Feature | Description |
|----------|------------|
| Grain Image Name | Saved grain image filename |
| Rice Type | Rice variety label |
| Height (mm) | Grain length |
| Width (mm) | Grain width |
| Average Color | Mean RGB value |

---

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-Image

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Automated-Rice-Grain-Dataset-Creation-And-Morphological-Feature-Analysis.git
```

Move into the project directory:

```bash
cd Automated-Rice-Grain-Dataset-Creation-And-Morphological-Feature-Analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Requirements

```text
numpy
pandas
scikit-image
```

---

## Usage

Place input images inside the dataset directory:

```text
dataset/
├── image1.jpg
├── image2.jpg
└── image3.jpg
```

Run the script:

```bash
python src/main.py
```

---

## Output

The script generates:

### Processed Grain Images

```text
processed_grains/
├── RiceA_Grain_0001.jpg
├── RiceA_Grain_0002.jpg
└── ...
```

### Metadata File

```text
processed_grains/metadata.csv
```

Example:

| Grain Image Name | Rice Type | Height (mm) | Width (mm) |
|------------------|-----------|-------------|------------|
| RiceA_Grain_0001.jpg | RiceA | 7.52 | 2.18 |
| RiceA_Grain_0002.jpg | RiceA | 7.35 | 2.10 |

---

## Dataset

The rice grain image dataset used in this project was independently created by the author for research and experimentation purposes.

The complete dataset is not included in this repository due to storage considerations. Sample images may be provided for demonstration purposes.

---

## Applications

- Agricultural research
- Rice quality assessment
- Grain classification systems
- Computer vision education
- Machine learning dataset generation

---

## Future Improvements

- Automatic rice variety classification
- Deep learning-based segmentation
- Shape descriptor extraction
- Batch processing interface
- Web-based visualization dashboard

---

## Author

**Sameer Javed Khan**

GitHub: https://github.com/sameer-javed-khan

---

## License

This project is released under the MIT License.