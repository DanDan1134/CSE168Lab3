# TensorFlow Object Detection (TFOD) - Gesture Detection Lab

## Step-by-Step Instructions

### **Answer: Use Jupyter Notebook**

You will code this in **Jupyter Notebook**, not a regular IDE. The instructions specifically mention using Jupyter Notebook, and it's the standard tool for TensorFlow Object Detection projects.

---

## 📋 **What Goes Where? Quick Guide**

**Do in Terminal/Command Prompt (Anaconda Prompt):**

- ✅ Steps 1-3: Cloning repos, setting up environment, installing packages
- ✅ Step 3: Setting up TensorFlow Object Detection API
- ✅ Step 10-11: Training and evaluation (can also run from Jupyter)

**Do in Jupyter Notebook:**

- ✅ Step 5: Image collection (using webcam)
- ✅ Step 7: Converting annotations to TFRecord
- ✅ Step 10-11: Training and evaluation (via notebook cells)
- ✅ Step 12: Testing/detection on images/video

**Do in Separate Tools:**

- ✅ Step 6: Labeling images (uses LabelImg - a separate GUI application)

**Summary:** Setup is done in terminal, but the **main project work** (image collection, training, detection) is done in **Jupyter Notebook**.

---

## Prerequisites Checklist

Before starting, ensure you have:

- ✅ Git installed
- ✅ **Python 3.7-3.9** installed (download from https://www.python.org/downloads/)
  - **Important:** Check "Add Python to PATH" during installation
- ✅ **Anaconda (OPTIONAL)** - You can use regular Python instead (see Step 2)
- ✅ Microsoft Visual Studio 2019 or above (Community Version) - For compiling some packages

---

## Step 1: Clone the TFOD Course Repository

1. Open **Command Prompt** or **PowerShell** (or Anaconda Prompt if you have it)
2. Navigate to your project directory:
   ```bash
   cd C:\Users\danie\Downloads\Programs\CSE168Lab3
   ```
3. Clone the repository:
   ```bash
   git clone https://github.com/nicknochnack/TFODCourse.git
   ```
4. Navigate into the cloned folder:
   ```bash
   cd TFODCourse
   ```

---

## Step 2: Set Up the Environment

### Option A: Use Anaconda (Recommended - If you have Anaconda installed)

**Anaconda makes this easier!** It includes Jupyter Notebook and handles package management well.

1. **Open Anaconda Prompt** from the Start Menu (search "Anaconda Prompt")

2. Navigate to your project:

   ```bash
   cd C:\Users\danie\Downloads\Programs\CSE168Lab3\Lab3_Part2\TFODCourse
   ```

3. Create conda environment:

   ```bash
   conda create -n tfod python=3.9
   ```

   - Type `y` when prompted

4. Activate the environment:

   ```bash
   conda activate tfod
   ```

   - You should see `(tfod)` at the start of your prompt

5. **Jupyter Notebook is already included with Anaconda!** No need to install it separately.

6. Verify Python version (should be 3.9):
   ```bash
   python --version
   ```

### Option B: Use Python venv (Alternative - If you don't have Anaconda)

**Use Windows Command Prompt or PowerShell** (not Git Bash/WSL for easier setup):

1. **Open Command Prompt** (Win + R, type `cmd`) or **PowerShell**

2. Navigate to your project:

   ```bash
   cd C:\Users\danie\Downloads\Programs\CSE168Lab3\Lab3_Part2\TFODCourse
   ```

3. **Check if Python is installed:**

   ```bash
   python --version
   ```

   - If you see an error, download Python from https://www.python.org/downloads/
   - **Important:** During installation, check "Add Python to PATH"

4. **Create a virtual environment:**

   ```bash
   python -m venv tfod_env
   ```

5. **Activate it:**

   ```bash
   # In Command Prompt:
   tfod_env\Scripts\activate

   # In PowerShell (if you get an error, run this first):
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   tfod_env\Scripts\activate

   # In Git Bash (use forward slashes and source):
   source tfod_env/Scripts/activate
   ```

   **You should see `(tfod_env)` at the start of your prompt when activated.**

6. **Verify Python version** (should be 3.7-3.9):
   ```bash
   python --version
   ```

### Install Required Packages

After activating your environment (conda or venv), install packages:

1. **Jupyter Notebook (Already installed with Anaconda!):**

   - ✅ **If using Anaconda (Option A):** Jupyter Notebook is already included! **Skip this step.**

   - ⚠️ **If using venv (Option B):** Install it:
     ```bash
     pip install notebook
     # OR for JupyterLab:
     pip install jupyterlab
     ```

   **Note:** Both JupyterLab and Jupyter Notebook work for this project. Anaconda includes Jupyter Notebook by default.

2. Install TensorFlow:

   ```bash
   pip install tensorflow
   ```

3. Install other required packages (you'll install these as needed when errors occur):

   ```bash
   pip install opencv-python matplotlib pillow lxml Cython contextlib2 pycocotools
   ```

   **Note:** If `pycocotools` fails on Windows, try:

   ```bash
   pip install pycocotools-windows
   ```

---

## Step 3: Set Up TensorFlow Object Detection API

1. Download the TensorFlow Models repository:

   ```bash
   git clone https://github.com/tensorflow/models.git
   ```

2. Navigate to the research folder:

   ```bash
   cd models/research
   ```

3. Compile protobufs (Windows):

   **Option A: Install protoc via pip (Easier):**

   ```bash
   # Install grpc-tools (includes protoc):
   pip install grpcio-tools

   # Then compile the protos:
   python -m grpc_tools.protoc --python_out=. --proto_path=. object_detection/protos/*.proto
   ```

   **Option B: Install protoc manually (If Option A doesn't work):**

   1. Download protoc from: https://github.com/protocolbuffers/protobuf/releases
      - Download `protoc-XX.X-win64.zip` (latest version)
   2. Extract the zip file
   3. Copy `protoc.exe` to a folder (e.g., `C:\protoc`)
   4. Add that folder to your Windows PATH:
      - Search "Environment Variables" in Windows
      - Edit "Path" under System Variables
      - Add the folder containing protoc.exe
   5. Close and reopen Anaconda Prompt
   6. Navigate back to `models/research` and run:
      ```bash
      protoc object_detection/protos/*.proto --python_out=.
      ```

   **Option C: Skip protoc compilation (Try this first - sometimes not needed):**

   You can try skipping this step and going directly to `pip install .`. Some TensorFlow versions don't require this step.

4. Install the object detection API:

   **First, copy the setup.py file:**

   ```bash
   # For TensorFlow 2 (most likely what you're using):
   copy object_detection\packages\tf2\setup.py setup.py

   # OR if you're using TensorFlow 1:
   # copy object_detection\packages\tf1\setup.py setup.py
   ```

   **Then install:**

   ```bash
   pip install .
   ```

   **Note:** On Windows, use backslashes (`\`) in the copy command. On Linux/Mac, use forward slashes (`/`).

5. Test the installation:
   ```bash
   python object_detection/builders/model_builder_tf2_test.py
   ```

---

## Step 4: Prepare Your Project Structure

1. In your `TFODCourse` folder, you should see:

   - `Tensorflow` folder (for models)
   - `workspace` folder (for your project)
   - Jupyter notebook files

2. Create folders for your gesture detection project:
   ```
   workspace/
   ├── images/
   │   ├── train/
   │   └── test/
   ├── annotations/
   ├── models/
   └── pre-trained-models/
   ```

---

## Step 5: Image Collection (Part A) - **IN JUPYTER NOTEBOOK**

You need to collect images for **4 different gestures**. Choose one method:

### Option 1: Using Webcam (Recommended) - **DO THIS IN JUPYTER NOTEBOOK**

1. **Open Jupyter Notebook:**

   - In your terminal (with environment activated), run:
     ```bash
     jupyter notebook
     ```

   ```
   - This opens Jupyter in your browser

   ```

2. **Open the image collection notebook:**

   - Navigate to `1. Image Collection.ipynb` in the TFODCourse folder
   - Click to open it

3. **Run the cells** to capture images using your webcam
4. Capture images for each of your 4 gestures:
   - Gesture 1: Capture ~50-100 images
   - Gesture 2: Capture ~50-100 images
   - Gesture 3: Capture ~50-100 images
   - Gesture 4: Capture ~50-100 images
5. Split images: 80% for training (move to `images/train/`), 20% for testing (move to `images/test/`)

### Option 2: Manual Transfer

1. Take photos with your phone for each gesture
2. Transfer images to your computer
3. Organize them into `images/train/` and `images/test/` folders

---

## Step 6: Label Your Images

1. Install LabelImg tool:

   ```bash
   pip install labelImg
   ```

2. Open LabelImg:

   ```bash
   labelImg
   ```

3. For each image:
   - Draw bounding boxes around the gesture
   - Label each box with the gesture name (e.g., "thumbs_up", "peace", etc.)
   - Save the XML annotation files in the `annotations/` folder

---

## Step 7: Convert Annotations to TFRecord Format - **IN JUPYTER NOTEBOOK**

1. **In Jupyter Notebook**, open the training notebook (`2. Training and Detection.ipynb`)
2. Find the cell that converts XML annotations to TFRecord format
3. Run the cell to convert your XML annotations to TFRecord format (required by TensorFlow)
4. This creates `.record` files for training and testing

---

## Step 8: Download Pre-trained Model

1. Download a pre-trained model from TensorFlow Model Zoo:
   - Go to: https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md
   - Download a model like `SSD MobileNet V2 FPNLite 320x320` (good for beginners)
   - Extract it to `pre-trained-models/` folder

---

## Step 9: Configure Training Pipeline

1. Copy the config file from the pre-trained model folder
2. Modify it to:
   - Point to your TFRecord files
   - Set the number of classes (4 for your 4 gestures)
   - Adjust batch size, learning rate, etc.
3. Create a `label_map.pbtxt` file with your 4 gesture classes

---

## Step 10: Train the Model (Part B) - **IN JUPYTER NOTEBOOK**

1. **In Jupyter Notebook**, open the training notebook (`2. Training and Detection.ipynb`)
2. **Run the training cell** (or you can run from terminal):
   ```bash
   python models/research/object_detection/model_main_tf2.py \
       --model_dir=models/my_ssd_mobnet \
       --pipeline_config_path=models/my_ssd_mobnet/pipeline.config
   ```
3. Training will take time (could be hours depending on your hardware)
4. Monitor the training process - you'll see loss values decreasing

---

## Step 11: Evaluate the Model - **IN JUPYTER NOTEBOOK**

1. **In Jupyter Notebook**, run the evaluation cell (or from terminal):
   ```bash
   python models/research/object_detection/model_main_tf2.py \
       --model_dir=models/my_ssd_mobnet \
       --pipeline_config_path=models/my_ssd_mobnet/pipeline.config \
       --checkpoint_dir=models/my_ssd_mobnet
   ```
2. This will generate:
   - **Precision**: How accurate your detections are
   - **Recall**: How many gestures you're detecting correctly
   - **Loss**: How well the model is learning

---

## Step 12: Export and Test Your Model - **IN JUPYTER NOTEBOOK**

1. **In Jupyter Notebook**, export the trained model for inference (run the export cell)
2. **In Jupyter Notebook**, use the detection cells to test your model with:
   - Test images
   - Real-time webcam feed
3. Verify that all 4 gestures are being detected correctly

---

## Troubleshooting Common Errors

### "Module not found" errors:

- Install the missing package: `pip install <package_name>`
- Common ones: `opencv-python`, `matplotlib`, `pillow`, `lxml`, `Cython`, `contextlib2`, `pycocotools`

### Protobuf errors:

- Make sure you compiled the protobufs correctly
- Re-run: `protoc object_detection/protos/*.proto --python_out=.`

### Path errors:

- Make sure all file paths in your config files are correct
- Use absolute paths if relative paths don't work

---

## Summary

**What you'll do:**

1. ✅ Set up TFOD API environment
2. ✅ Collect images for 4 gestures (Part A)
3. ✅ Label images with bounding boxes
4. ✅ Convert to TFRecord format
5. ✅ Train the model (Part B)
6. ✅ Evaluate model (get precision, recall, loss metrics)
7. ✅ Test detection on new images/video

**Tool:** Jupyter Notebook (not a regular IDE)

**Time estimate:**

- Setup: 1-2 hours
- Image collection: 1-2 hours
- Training: 2-6 hours (depending on hardware)
- Total: 4-10 hours

---

## Helpful Resources

- **TFODCourse GitHub**: https://github.com/nicknochnack/TFODCourse
- **YouTube Tutorial**: https://www.youtube.com/watch?v=yqkISICHH-U
- **TensorFlow Object Detection API**: https://github.com/tensorflow/models/tree/master/research/object_detection
