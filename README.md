# Image_Classification_Exactitudes
Portrait classification project completed Fall 2026 for machine learning course

# Exactitudes: Exploring Visual Identity Through Machine Learning

## Project Overview

In this project, I used machine learning algorithms to identify and classify patterns in the portrait photography project Exactitudes by Ari Versluis and Ellie Uyttenbroek.

Exactitudes is a series of individual portraits that the artists have classified into groups that they then labeled according to characteristics the portraits share. Some examples are: Dealers, Femme and July First. The artists explain that thier project is one of semiotics: they seek to explore how a person's appearance can encode certain messages that may be readable to various degrees by others.

In this project, I specifically investigate to what extent convolutional neural networks (CNN) can succeed in recognizing patterns present in each photo group and how machine learning classification systems might differ from human-driven grouping strategies.

## Dataset

The dataset was manually assembled from publicly accessible metadata and photographs on [Exactitudes.com](https://exactitudes.com/).

It contains approximately 2,452 portraits from multiple photographic series.

Each observation represents an individual portrait, with the following metadata:

| Column | Description |
|---|---|
| `series_id` | Unique identifier for the photographic series |
| `series_name` | Name of the series |
| `year` | Year when the portrait was taken |
| `location` | Location where the portrait was taken |
| `filename` | Original image filename |
| `url` | URL of the original photograph |
| `image_path` | Relative path to a locally stored, compressed version of the photograph |

Images are resized to fit within 224 × 224 pixels, preserving their original aspect ratios.

## Research Question:

* **CNN image classification:** Can machine learning algorithms reproduce human classifications? How accurately can ML algorithms predict the original series to which the portrait belongs? What does the algorithm use to classify photographs? How can the althorithm's classification system be visualized to understand which portraits are most "related" to one another? 
## Project Structure

```text
Image_Classification_Exactitudes/
├── README.md
├── data/
|   ├── exactitudes_images.zip
|   └── exactitudes_with_images.csv
├── data_notebooks/
│   ├── 01_Dataset_Creation.ipynb
│   ├── 02_Downloading_Compressed_Images.ipynb
└──project_notebooks/
    └── CNN.ipynb
```

The repository contains data, metadata, documentation, and analysis. 

The photographs are used for educational research and should not be redistributed publicly.

## Tools and Technologies

- Google Colab / Jupyter Notebook / VS Code
-  Python
- pandas and NumPy
- scikit-learn
- Matplotlib
- Pillow

## Image Rights and Attribution

All original photographs are the work of **Ari Versluis and Ellie Uyttenbroek**, creators of Exactitudes.

Official website: https://exactitudes.com/

The photographs are used for educational research under the site's stated personal-use permissions. Full sized image files are not redistributed through this repository.

The dataset and analysis are independently developed and are not affiliated with or endorsed by the artists.

COPYRIGHT PERMISSION NOTICE Copyright in the documents provided in this site (including, without limitation, the trade marks of Exactitudes, logos, graphics, text, photos, designs, logos, icons, images, data and software) are owned by or licensed to Exactitudes and it’s affiliates. You are authorized to use this material only for personal, non-commercial purposes. You may download, print and store copies of this material for your own personal, non-commercial use, provided this Copyright Permission Notice is included in all such copies. You may not charge anyone for use of the material and you may not publish, duplicate or otherwise distribute the material to others without prior consent from Exactitudes. You may not modify the material in any way, without the prior written permission of the copyright owner. Except as expressly stated in this legal notice, no rights or licenses to the material, or any portion thereof, shall be granted or implied. For publication and press inquiries, please view our contact pages at www.exactitudes.com
