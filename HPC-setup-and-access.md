## 🚀 Step-by-Step Guide to HPC Awesomeness

### Step 1: Log In with CI Logon 🔐
Let’s get you authenticated! Here’s how:  

1. **Head to the CI Logon Page**  
   Open the CI Logon portal. You’ll see a consent form asking for some info. 📝  
    
2. **Review the Attribute Release**  
   The CSUSB HPC needs access to:  
   - Your CI Logon user ID 🆔.  
   - Your name 📛.  
   - Your email address 📧.  
   - Your username and affiliation from your identity provider 🏢.  
   If you’re okay with this, proceed. If not, you can stop here! 🚫  

3. **Select Your Identity Provider & Log In**  
   - Pick your institution from the dropdown (e.g., "California State University, San Bernardino" 🎓).  
   - Check the "Remember this selection" box if you don’t want to choose again next time ✅.  
   - Hit the **Log On** button to move forward! 🚪   

### Step 2: Launch Your JupyterHub Server 🖥️
Now that you’re logged in, let’s fire up your server! 🔥  

1. **Go to Server Options**  
   Once you’re in JupyterHub, look for **Server Options** and click it. You’ll see a page to configure your server settings. 🛠️  

2. **Tweak the Advanced Options**  
   Time to customize your setup! Here’s what you can adjust:  
   - **GPUs**: Slide to choose up to 6 GPUs (default is 0). Need a specific type? Pick from the dropdown (e.g., "Any," "RTX-A4000," "A100"). 🖼️  
   - **Cores**: Slide to select up to 128 cores (default is 4). More cores, more power! ⚡  
   - **RAM**: Slide to allocate up to 512 GB of RAM (default is 16). Go big if you’re running heavy tasks! 🧠  
   *Pro Tip*: Use the arrow keys to fine-tune the sliders! ⬅️➡️  

3. **Choose Your Software Stack 🖌️**  
   Pick the image that suits your needs. Here are some options you might see (as shown in the screenshot below):  
   - Stack Data Science - Gurobi 📊  
   - Stack Desktop Apps - VS Code 🖥️  
   - Stack PyTorch 🔥  
   - Stack Tensorflow + PRF Packages 🤖  
   Click the radio button next to your choice (e.g., "Stack Minimal"). ✅  
   ![Stack Selection Page](attachment://stack_selection_screenshot.jpg)  

4. **Start Your Server! 🚀**  
   Double-check your settings, then hit the big orange **Start** button to launch your server! 🎉  
   *Important Note*: When you’re done or want to switch stacks, stop the server by going to **File > Hub Control Panel > Stop Server**. Don’t hog those resources! 😅  

### Step 3: Get to Work in JupyterHub 🏃‍♀️
Your server is live—let’s explore! 🌍  

1. **Check Out the Launcher Page**  
   You’ll land on the JupyterHub Launcher page with tons of options (see the screenshot below):  
   ![JupyterHub Launcher Page](attachment://jupyterhub_launcher_screenshot.jpg)  
   - **Notebook**: Start a Jupyter Notebook (e.g., Python 3 🐍).  
   - **Console**: Open a Python console for quick commands 📟.  
   - **Other**: Launch a Terminal, create a Text File, Markdown File, Python File, or check Contextual Help 📚.  

2. **Open a Notebook or File**  
   - Click **Notebook** and select "Python 3 (ipykernel)" to start coding! ✍️  
   - Browse your file system (e.g., "scratch-drive," "shared") to open existing files or create new ones. 📂  

3. **Run Your Code & Save**  
   Write your code, run it, and save your work often to keep it safe! 💾  

## 🎉 Bonus: Example Workflow
Here’s a quick example of how you might use this setup:  
1. Log in via CI Logon with your university credentials. 🏫  
2. Set up your server with 2 GPUs, 8 cores, 32 GB RAM, and the "Stack Tensorflow + PRF Packages" image. 🤖  
3. Start the server, launch a Python 3 notebook, and write a TensorFlow script. 📜  
4. Run your script and save your notebook to "scratch-drive." 💾  

## 💡 Tips & Tricks
- Always stop your server when you’re done to free up resources for others! (File > Hub Control Panel > Stop Server) 🛑  
- Need help? Check the FAQs or email help@cilogon.org. 📧  

You’re now an HPC pro! Go crunch some data and have fun! 🎈  

---

Happy coding! 🚀