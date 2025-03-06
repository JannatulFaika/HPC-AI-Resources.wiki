# 🚀 Ultimate Deep Neural Network (DNN) Workshop for Beginners! 🤖

Welcome to the ultimate hands-on workshop where you’ll learn how to build and train a Deep Neural Network (DNN) from scratch in Python using TensorFlow and Keras. This is a step-by-step guide that covers everything you need to know, even if you’ve never written code before! Let’s dive in! 🏊‍♂️

---

## 🟥🖥️ What You’ll Learn 🎓
🟥Removed a line to imitate the intro workshop

✅ Understand what a Deep Neural Network (DNN) is and how it works.  
✅ Build your own simple DNN to predict outputs from input data.  
✅ Learn how to train the DNN using real-world data.  
✅ Make predictions using the trained model.  
✅ Visualize the training process and the results.  

---
## 🟥🛠️ What You’ll Need 🧰
🟥Added the points below
 - A computer (Windows, macOS, or Linux). 💻
 - Google Colab (no installation required!). 🌐
 - Curiosity and enthusiasm for AI! 🤩

---
## 🧠 What is a Deep Neural Network (DNN)?
A **Deep Neural Network (DNN)** is a type of machine learning model designed to recognize patterns. It is made up of **layers of neurons**, which are simple mathematical functions that process data. Each neuron receives an input, processes it, and passes the result to the next neuron in the network.

### Here are some key terms to understand before we dive into the code:
### What is a Neuron?
A neuron is the basic unit of a neural network. It receives input, processes it, and sends output to the next neuron. Think of it like a brain cell that helps in decision-making!

### Comparing Human Brain with Neural Network

*Caption: Comparing Human Brain with Neural Network*  

### Why Use a Deep Neural Network?
DNNs are powerful models that can learn complex patterns in data. They are widely used in:

- **Image Recognition** (Face ID, self-driving cars 🚗)
- **Speech Recognition** (Siri, Alexa 🎙️)
- **Medical Diagnosis** (Detecting diseases from X-rays 🏥)

Even though the Iris dataset is simple, using a DNN will help you understand the basics of deep learning, preparing you for more advanced AI projects!

## 🛠️ Key Terms in Deep Neural Networks
| Term          | Meaning                                              | Example                            |
|---------------|------------------------------------------------------|------------------------------------|
| Model 🤖      | The AI brain that learns from data and makes predictions. | A trained model classifies flowers 🌸 |
| Dense Layer 🏗️| A layer where every neuron connects to every neuron in the next layer. | A classroom where everyone communicates |
| Epochs 🔄     | The number of times the model sees the entire dataset. | Practicing math 50 times to improve 📚 |
| Optimizer ⚙️  | Adjusts weights to improve learning.                | Adjusting basketball shots to score more 🏀 |
| Loss Function ❌ | Measures how wrong predictions are.               | A test score showing mistakes      |

### 🖼️ Deep Neural Network Visual Representation

*Caption: Comparing Human Brain with Neural Network*  

---

## 🖼️ Visualizing a Simple DNN
Below is a simple diagram of a **Deep Neural Network (DNN)**:

```
+------------------+
|     Input        |  <-- Input layer (Your data goes here)
|     (Features)   |
+------------------+
        |
        V
+------------------+
| Hidden Layer 1   |  <-- Hidden layers (Where the model learns)
+------------------+
        |
        V
+------------------+
| Hidden Layer 2   |  <-- More hidden layers (Extracts more complex patterns)
+------------------+
        |
        V
+------------------+
|     Output       |  <-- Output layer (Final prediction result)
+------------------+
```
🟥 Removed the layers explanation

---

## 💻 Step-by-Step Tutorial: Building Your First DNN

### 🚀 Step 1: Open Google Colab
1. Go to [Google Colab](https://colab.research.google.com/).
2. Click on **+ New Notebook** to create a new notebook.

---
### 📦 Step 2: Install and Import Libraries
First, let’s import the libraries we need. We will use **TensorFlow** for building the DNN and **NumPy** for handling data.

[ChatGPT explanation for the code](https://chatgpt.com/share/67ca004a-fef4-800b-987e-671a30ff0cf1)

```python
import tensorflow as tf  # For building deep neural networks
from tensorflow import keras  # For simplifying the model creation
import numpy as np  # For numerical operations and data handling
import matplotlib.pyplot as plt  # For visualizing training progress
```

Click **Run** to load the libraries.

---
### 📊 Step 3: Prepare the Data
We’ll create some simple data where the output is simply double the input. The **DNN** will learn this relationship.

[ChatGPT explanation for the code](https://chatgpt.com/share/67ca0186-8ff4-800b-abe8-364590c0c133)

```python
# Create simple data (X) and corresponding output (y)
X = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], dtype=float)  # Input data
y = np.array([2, 4, 6, 8, 10, 12, 14, 16, 18, 20], dtype=float)  # Output data
```

Click **Run** to create the data.

---
### 🛠️ Step 4: Build the DNN Model
Now, let’s build our **neural network** using Keras. The model will have two layers:
- **Hidden layer** with 10 neurons using the **ReLU** activation function.
- **Output layer** with 1 neuron (predicting a single number).

[ChatGPT explanation for the code](https://chatgpt.com/share/67ca01ed-4a18-800b-962c-934055588d31)

```python
# Create a simple neural network model with two layers
model = keras.Sequential([
    keras.layers.Dense(10, activation='relu', input_shape=(1,)),  # Hidden layer with 10 neurons and ReLU activation
    keras.layers.Dense(1)  # Output layer with 1 neuron
])

# Compile the model with an optimizer and a loss function
optimizer = tf.keras.optimizers.SGD(learning_rate=0.001) # specifing the learning_rate=0.001 sets small, stable steps for better accuracy
model.compile(optimizer='sgd', loss='mse')  # 'sgd' is the method for updating the model's learning
```

Click **Run** to build the model.🟥Added a line in the code to get the desirable output

---
### 🎓 Step 5: Train the Model
Next, we’ll **train the model** on our data. Training means the model will **learn the patterns** in the data over several **epochs** (iterations).

[ChatGPT explanation for the code](https://chatgpt.com/share/67ca025b-ade4-800b-bf43-6488eff2a594)

```python
# Train the model for 100 epochs (iterations)
history = model.fit(X, y, epochs=1000, verbose=0)  # The model learns over 1000 iterations
```

Click **Run** to start training.

---
### 📈 Step 6: Visualize Training Progress
Let’s visualize how well the model is learning by plotting the **loss function**. The loss shows **how much error remains** in the model’s predictions.

[ChatGPT explanation for the code](https://chatgpt.com/share/67ca02b2-d480-800b-808b-fd0613286131)

```python
# Create a graph showing the loss (error) during training
plt.plot(history.history['loss'])
plt.xlabel('Epochs')  # X-axis shows the number of iterations
plt.ylabel('Loss')  # Y-axis shows how much error remains
plt.title('Training Progress')
plt.show()  # Display the graph
```

Click **Run** to see the graph.

---
### 🔮 Step 7: Make Predictions
Now that the model is trained, let’s see how well it predicts. We’ll give it an **input of 11** and check if it predicts **22** (since the relationship is simply output = input * 2).

[ChatGPT explanation for the code](https://chatgpt.com/share/67ca0315-2c4c-800b-ac34-b964843c4115)

```python
# Ask the model to predict the output for input 11
prediction = model.predict(np.array([11]))
print("Predicted Output for Input 11:", prediction[0][0])
```

Click **Run** to get the prediction. 🟥Removed a line here

---

##  🟥📌 Let's see two more examples


## 📌 Example 1: Learning the Square Function


[ChatGPT explanation for the code](https://chatgpt.com/share/67ca0397-4e18-800b-8160-0d41b77cee50)

```python
import tensorflow as tf  # TensorFlow for deep learning
from tensorflow import keras  # Simplifies model building
import numpy as np  # Handles numerical operations
import matplotlib.pyplot as plt  # For visualizing training progress

# Modify the dataset to learn the square function 
X = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], dtype=float)  # Input data
y = X ** 2  # Output is the square of the input

# Create a new model
model = keras.Sequential([
    keras.layers.Dense(10, activation='relu', input_shape=(1,)),  # Hidden layer with 10 neurons
    keras.layers.Dense(1)  # Output layer with 1 neuron
])

# Compile and train the model
model.compile(optimizer='adam', loss='mse')  # Using Adam optimizer for better learning
model.fit(X, y, epochs=100, verbose=0)  # Train for 100 iterations

# Test the model with a new value
prediction = model.predict([11])
print("Predicted Output for Input 11:", prediction[0][0])  # Expected: Close to 121
```

---

## 📌 Example 2: Learning the Half Function

[ChatGPT explanation for the code](https://chatgpt.com/share/67ca0439-d548-800b-a911-e198620edd59)

```python
# Modify the dataset to learn the half function
X = np.array([2, 4, 6, 8, 10, 12, 14, 16, 18, 20], dtype=float)  # Input data
y = X / 2  # Output is half of the input

# Create a new model
model = keras.Sequential([
    keras.layers.Dense(10, activation='relu', input_shape=(1,)),  # Hidden layer with 10 neurons
    keras.layers.Dense(1)  # Output layer with 1 neuron
])

# Compile the model
model.compile(optimizer='sgd', loss='mse')  # Using SGD optimizer for training

# Train the model
model.fit(X, y, epochs=100, verbose=0)  # Training with 100 epochs

# Test the model with a new value
prediction = model.predict([22])
print("Predicted Output for Input 22:", prediction[0][0])  # Expected: Close to 11
```

## 🟥 🎯 Quick Challenge 🏆

Try modifying the model to predict triple the input instead of double.

### Challenge Steps:
1. Change the output values in `y` to be `3 * X`.
2. Train the model again.
3. Test the prediction for input `11`.
4. Does the output match your expectations? 🤔

---

## 🎯 Wrap-Up: Congratulations!
You’ve just built and trained your very first **Deep Neural Network (DNN)!** 🎉

Here’s what you accomplished:

✅ **Built** a simple neural network model.  
✅ **Trained** it using basic data.  
✅ **Visualized** the learning progress.  
✅ **Made predictions** using the trained model.  

Now you can apply what you’ve learned to more complex datasets and 🟥 real-world problems! 🚀

---

## 🏁 Next Steps
To continue your AI journey, try:
- Using **real-world datasets** like images or text.
- Experimenting with more **complex architectures** with more hidden layers.
- Trying different **activation functions** like **sigmoid** or **tanh**.

🚀 **Keep practicing, and you’ll soon be creating cutting-edge AI models!**

---

## 📚 Additional Resources
- [TensorFlow Documentation](https://www.tensorflow.org/api_docs)
- [Keras Documentation](https://keras.io/)
- **Deep Learning Book by Ian Goodfellow**
