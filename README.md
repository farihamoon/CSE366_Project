# CustomCNN_CSE366 – Group D

## Group Members

1. Fariha Khandaker Moon (2022-2-60-047)
2. K.M Iftekhar Uddin (2022-2-60-034)
3. Omar Faisal Shanto (2022-2-60-125)
4. Mahmudul Hasan Hamim (2022-2-60-079)

---

## Dataset Path

- **Source:** [Carambola Leaf & Fruit Dataset for Disease Detection and Classification](https://data.mendeley.com/datasets/f35jp46gms/1)
- **Local Project Structure Example:**

[your_root_folder]/
CustomCNN_CSE366.ipynb
custom_cnn_best.pt
Carambola Leaf & Fruit Dataset for Disease Detection and Classification/
Processed Dataset/
[class folders: Healthy Fruits, Unhealthy Fruits, etc.]

- **Note:** We used the **Processed Dataset** folder for experiments, but you may select Augmented/Original as desired.

---

## Colab/Notebook Info

- **Notebook location:**  
_Project was implemented and tested entirely on a local Jupyter Notebook (`CustomCNN_CSE366.ipynb`). No Google Colab link is available._
- **Dependencies:**  
- Python 3.7+
- torch, torchvision, numpy, matplotlib, pandas, scikit-learn, seaborn

---

## Reproducibility Steps

1. **Download** the dataset from the official [Mendeley link](https://data.mendeley.com/datasets/f35jp46gms/1) and extract to your project directory, maintaining the folder structure as above.
2. **Place** the notebook (`CustomCNN_CSE366.ipynb`) in the root of your project folder (same level as the dataset directory).
3. **Edit** the `data_dir` path in the notebook code to match your own system, e.g.:
 ```python
 data_dir = r"C:\Users\[YourUsername]\Desktop\data science\ml model\366 project\Carambola Leaf & Fruit Dataset for Disease Detection and Classification\Processed Dataset"

---


Install the required Python libraries (if not already):

- pip install torch torchvision numpy pandas matplotlib scikit-learn seaborn


Run all cells in CustomCNN_CSE366.ipynb sequentially. The notebook is organized into clearly labeled sections: data loading, preprocessing, model definition, training, and evaluation.

---

### Results & Model Checkpoint:

After training, the best model will be saved as custom_cnn_best.pt in the project root.

Evaluation results (precision, recall, F1, confusion matrix) will be displayed in the notebook output cells.
