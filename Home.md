# 🚀 Setting Up Your Local Environment for Deep Neural Networks (DNNs)

Welcome! This guide will help you set up your computer to work with Deep Neural Networks (DNNs). By the end, you'll be ready to build and train simple AI models. No advanced knowledge needed! 🎉

---
## 🎓 What You’ll Learn
- How to install Python and necessary libraries
- Setting up a virtual environment to manage dependencies
- Installing TensorFlow and other essential tools
- Running Jupyter Notebook for interactive coding
- Using Docker as an alternative setup (no installations needed!)

---
## 🔧 What You’ll Need
Before we start, make sure you have:
- ✅ A computer (Windows, Mac, or Linux)  
- ✅ Internet connection  
- ✅ Basic knowledge of computers (no coding experience needed!)  

We'll go step by step to make this easy! 

---
## 🛠️ Step 1: Install Python
Python is a programming language we will use to build DNNs.

### **Windows/macOS/Linux:**
1. Go to [Python Downloads](https://www.python.org/downloads/)
2. Click **Download** and install Python. Make sure to check the box that says _Add Python to PATH_.
3. To check if Python is installed, open **Command Prompt (Windows)** or **Terminal (Mac/Linux)** and type:
   ```sh
   python --version
   ```
   You may see an error message if you are a linux user that your system does not have python installed as a recognized command then 
type:
   ```sh
   python3 --version
   ```
   You should see something like `Python 3.10.5` (or a similar version).

---
## 🏗️ Step 2: Set Up a Virtual Environment (Recommended)
A virtual environment keeps your AI tools separate from other programs on your computer.

1. Open **Command Prompt (Windows)** or **Terminal (Mac/Linux)** and type:
   ```sh
   python -m venv dnn_env
   ```
   If that doesn't work, try:
     ```sh
     python3 -m venv dnn_env

2. If python -m venv gives an error, install the missing package:
     ```sh
     sudo apt install python3-venv
     ```       
3. Activate the virtual environment:
   - **Windows:**  
     ```sh
     dnn_env\Scripts\activate
     ```
   - **Mac/Linux:**  
     ```sh
     source dnn_env/bin/activate


✅ When it's activated, you'll see `(dnn_env)` before your commands.

---
## 📦 Step 3: Install TensorFlow and Other Tools
Now, let’s install the tools needed for building a DNN.
```sh
pip install tensorflow scikit-learn pandas matplotlib
```
✅ What are these for?
- **TensorFlow** → Builds AI models 🧠
- **scikit-learn** → Helps with data 📊
- **pandas** → Manages big tables of data 📄
- **matplotlib** → Draws charts 📈

Check if TensorFlow is installed:
```sh
python -c "import tensorflow as tf; print(tf.__version__)"
```
If you see a version number, you’re all set!

---
## 📂 Step 4: Install Jupyter Notebook (Optional but Useful)
Jupyter Notebook lets you write and run Python code interactively.

1. Open Command Prompt (Windows) or Terminal (Mac/Linux) and type:
```sh
pip install jupyter
```
To open it, type:
```sh
jupyter notebook
```
A browser window will open with Jupyter Notebook.

---
## 🐳 Step 5: Using Docker (No Installations Needed!)
If you don’t want to install anything, use **Docker**, which runs everything in a self-contained environment.

1. Download and install Docker from [Docker Get Started](https://www.docker.com/get-started)
2. After installing Docker, open Command Prompt (Windows) or Terminal (Mac/Linux) and type:

   ```sh
   docker run -p 8888:8888 tensorflow/tensorflow:latest-jupyter
   ```
3. Copy the link from the terminal and paste it into your browser to start coding!

---
## 🏆 Quick Challenges
Try these to test your setup:
- Run `import tensorflow as tf; print(tf.__version__)` and verify TensorFlow is installed.
- Open Jupyter Notebook and create a new Python file.
- Use Docker to run TensorFlow without installing anything locally.

---
## 🔧 Troubleshooting Tips
**Issue: Python not recognized?**  
➡ Restart your computer and ensure Python is added to PATH.

**Issue: TensorFlow installation failed?**  
➡ Try `pip install --upgrade pip` and then reinstall TensorFlow.

**Issue: Jupyter Notebook not opening?**  
➡ Run `jupyter notebook --generate-config` and try again.

---
## 📚 Additional Resources
- [Python Official Website](https://www.python.org/)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Jupyter Notebook Guide](https://jupyter.org/)

---
## ✅ What’s Next?
Now your setup is ready! You can:
- Load datasets like the **Iris dataset**
- Build and train a **Deep Neural Network (DNN)**
- Try different AI models!

In the next tutorial, we’ll build our first DNN! 🚀