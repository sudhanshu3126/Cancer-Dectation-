# Instructions for Running the Notebook and Application

## 1. Running the Jupyter Notebook

1. Open the notebook (`Lung_and_Colon_Cancer_Histopathological.ipynb`) in Google Colab.
2. Ensure the Colab runtime is set to use a GPU: **Runtime > Change runtime type > T4 GPU**.
3. Mount Google Drive when prompted by the first cell, and ensure the dataset
   (`lung_colon_image_set`) is available in your Google Drive at the path referenced
   in the notebook's dataset cell.
4. Run all cells in order from top to bottom (**Runtime > Run all**). The notebook will:
   - Copy the dataset from Drive to local Colab storage for faster access.
   - Perform data exploration, preprocessing, and augmentation.
   - Build, train, and evaluate a custom CNN and a pretrained EfficientNetB0 model.
   - Save the best-performing model (EfficientNetB0) as `best_pretrained_model.keras`.
5. The notebook takes approximately 30-45 minutes to run end to end on a T4 GPU.

## 2. Running the Streamlit Application

### Requirements
- Python 3.11 (recommended)
- Files needed in the same folder: `app.py`, `requirements.txt`,
  `best_pretrained_model.keras`, and the `examples/` folder (5 sample images).

### Steps
1. Open a terminal and navigate to the app folder:
   ```
   cd histopath-app
   ```
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Run the app:
   ```
   streamlit run app.py
   ```
4. The app will open automatically in your browser at `http://localhost:8501`.
   If it doesn't open automatically, copy that URL into your browser manually.
5. Upload a histopathological image, or click one of the 5 example thumbnails
   at the top of the page, to see the predicted class and confidence score.

### Live Deployed Version
The application is also deployed and accessible online at:
`https://histopathological-app.streamlit.app`
(no local setup required to use this version)
