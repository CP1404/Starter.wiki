# CP1401/CP5639 - Programming 1 
Students in **CP1401** ONLY need Python 3 and PyCharm:

1. Download and install Python 3 ​from: https://www.python.org/downloads/  
(Windows) Choose the option ​*Add Python to PATH*​ when you install.

2. Install PyCharm
* Download and install PyCharm. You do not need the Pro subscription.  
[Follow the process below to configure PyCharm and your first project](#PyCharm)

3. That's it. Do not install Kivy or Git.


# CP1404/CP5632 - Programming 2 

Students in Programming 2 need the following installed: 
* Python (3.10 - 3.13) - Please check [Kivy installation requirements](https://kivy.org/doc/stable/gettingstarted/installation.html) to ensure you pick a supported Python version.
* PyCharm
* Kivy (2.0+)
* Git

Each of these tools have their own instructions available online, but this guide is an attempt to compile all of the basic details you require in one place.  
Things change and your system might be different, and sometimes you'll find a different/better way is needed.  

# GitHub

If you do not have one already, create a GitHub account.  
Go to https://github.com and sign up with your JCU email address. *Be sure to use a username that easily identifies you.*  

**Note:** GitHub do not accept our my.jcu.edu.au addresses as student proof because non-student alumni also have these addresses.  
**So, in the following step, please choose the option that lets you upload proof, and upload a photo of your current student ID card with the date on it.**

Go to https://education.github.com/discount_requests/new and enter your details so you can get free private repositories and your GitHub 'pack' with a bunch of free bonuses: http://education.github.com/pack

# Git
Download and install git from https://git-scm.com/download  
There are a number of options for things like git-bash and what console you want to use... All of the defaults should be fine.

# Python

Download and install Python 3 ​from: https://www.python.org/downloads/  
Choose the option ​*Add Python to PATH*​ when you install.  
The Windows default location can be hard to find, so I recommend changing this to something more obvious and memorable like `C:\Python`. Choose to customise your installation:

![Choose to customise your Python installation and add to PATH](https://github.com/CP1404/Starter/blob/master/images/Python-Windows-Install-1.png)
![Choose a simple folder location for your Python installation](https://github.com/CP1404/Starter/blob/master/images/Python-Windows-Install-2.png)

# PyCharm

*After* you have installed Python...  

* Download and install PyCharm: https://www.jetbrains.com/pycharm/download/index.html  

**If you would like the Pro subscription for JetBrains software:**  
At last check, JetBrains doesn't accept `my.jcu.edu.au` addresses as proof of student status, so you will probably need to provide official documentation, not just your email address.

* Sign up for a free JetBrains account at: https://www.jetbrains.com/shop/eform/students using your JCU email address.
* Get the Pro subscription using your new account details.

## PyCharm Project & Configuration

> [!NOTE]  
> Your version of PyCharm may look different from our images and instructions below,
> but hopefully they are close enough for you to follow.

A PyCharm **project** is a folder on the computer that contains Python source code files and related resource files to make your
program run... but it's more than that.  
**Always do your coding in files that are part of a project - NOT just individual files you open.**

To make a new PyCharm project, click on **Create New Project** (not notebook) and choose **Pure Python**.  
PyCharm lets you choose where to store your new project and what interpreter to use.

- the **location** can be changed to any place you have access to. Use a folder that you will be able to find later

- the **interpreter** is the version of Python used to run our code.  
Select *"Custom environment"* and *"Select existing"* for Python 3.

![New project window - select existing interpreter](https://github.com/CP1404/Starter/blob/master/images/PyCharm-Project-Custom-Environment.png)

To add a source code file to the project:  
**Right-click** on the project name and select  
**New > Python File**  
![New file](https://github.com/CP1404/Starter/blob/master/images/PyCharm-New-Python-File.png)

To **run** a program, **right-click** in the code editor window and select the **run** option.  
![Run Program](https://github.com/CP1404/Starter/blob/master/images/PyCharm-Run-Right-Click.png)

If you see an underline in your code, move your mouse over it (**but don't click!**) to see what the issue is, and look at the action PyCharm suggests to fix it for you. Example:  
![Highlight suggestion in PyCharm](https://github.com/CP1404/Starter/blob/master/images/PyCharm-Formatting-Warning.png)

If you don't see underlines for formatting warnings, change the following setting:  
**File (or PyCharm on Mac) > Settings > Editor > Inspections**  
Search for "PEP" and select "PEP 8 Coding Style Violation" then change the severity to "Weak Warning" as in this
screenshot:
![Inspections settings in PyCharm](https://github.com/CP1404/Starter/blob/master/images/PyCharm-Inspections.png)

**Do this now to get full marks for formatting...**  
When we mark your assignments, we count the number of lines that PyCharm's "Reformat Code" has to reformat. So, let's test this together.  
Write some code with some formatting problems, like missing spaces around operators and extra blank lines:

```python
#Incorrect spacing for this comment, spaces around operator below, and too many blank lines
value=3 



print( value)
```
![Highlighted warnings in PyCharm](https://github.com/CP1404/Starter/blob/master/images/PyCharm-Formatting-Warnings-1.png)

Now press the shortcut key (Ctrl+Alt+L), or choose the menu option `Code > Reformat Code`.  
Look at the number it shows. In this case, you should see: `Formatted 5 lines`.  
![Lines Reformatted message in PyCharm](https://github.com/CP1404/Starter/blob/master/images/PyCharm-Formatting-Warnings-2.png)

Now press it again. You should see: `No lines changed: content is already properly formatted`.  
![No Lines Reformatted message in PyCharm](https://github.com/CP1404/Starter/blob/master/images/PyCharm-Formatting-Warnings-3.png)

Make sure you always fix your formatting!

### Turn GenAI Off

> [!WARNING]
> We love being productive, and we don't want you to waste time, BUT...  
> We're not just trying to get through this work as quickly as possible. What we really want is to **learn**.  
> With this in mind, we are purposely choosing NOT to use AI in this subject at all.  
> So, turn off PyCharm's very handy AI full line completion now.

Open the settings:  
**File (or PyCharm on Mac) > Settings > Editor > General > Inline Completion**  
**Untick** "Enable local Full Line completion suggestions"

![PyCharm Full Line completion settings](https://github.com/CP1404/Starter/blob/master/images/PyCharm-Full-Line-Completion.png)

# Kivy

Kivy is a Python package, and you can install it and any other packages via PyCharm.  

> [!IMPORTANT]
> You must use the same interpreter for your projects as you install packages in. 
> If you know what you're doing using a Virtual Environment, or are keen to learn, then you are welcome to use one.  
> If you always use the existing system interpreter instead of a virtualenv, you may find this easier. 

With a PyCharm project open, you can install the Kivy package as you would any Python package via PyCharm:  

* Windows: File > Settings > Python > Interpreter  
Mac: PyCharm > Settings > Python > Interpreter)  
* Click the + button to install 
* Search for "Kivy" and click Install Package
  
![Install Kivy package in the Settings window](https://github.com/CP1404/Starter/blob/master/images/Python-Install-Kivy-Package.png)

Add KV language auto-completion and syntax highlighting. This is needed because PyCharm does not know about KV language by default:

* Download this file https://github.com/Zen-CODE/kivybits/blob/master/IDE/PyCharm_kv_completion.jar?raw=true
* On PyCharm’s File menu, import the settings: File > Manage IDE Settings > Import Settings... or File > Import (depending on your OS)
* Select the .jar file you just downloaded and click OK on the dialog with file types ticked.
* Restart PyCharm.

# Test Your Setup

To test it's all working, create a PyCharm project (if you haven't already), **making sure to select the interpreter where you installed Kivy**.  

Create a new Python file, and enter the code from https://github.com/CP1404/Starter/blob/master/check_setup.py (or download this file to your project folder.  
Run it by right-clicking in the code window and choosing "Run..."  
If it works, you should see a nice big `hello world` button.  
**Celebrate!**  

You can also test your Git & GitHub setup by using PyCharm to clone a repository and run the code:  
Select *VCS > Get from Version Control > GitHub*  
Then login with your GitHub credentials. 
Enter our starter repo URL: `https://github.com/CP1404/Starter` in the prompt, clone it to a new folder and open this as a new project.  

If you need help, please ask.

# Advanced

If you get an error like the following when using `pylint` with Kivy code:

    Kivy: Instance of 'Button' has no 'bind' member

This means that pylint is not able to find the bind method because it comes from cython code.  
Set pylint configuration to check this code. See [Stack Overflow Q&A](https://stackoverflow.com/questions/65656782/kivy-instance-of-xxxx-has-no-bind-member)

If you don't have a `.pylintrc` file, create one with the terminal command:

    pylint --generate-rcfile > ~/.pylintrc


Edit the file, find the line with 'whitelist', and change it to:

    extension-pkg-whitelist=kivy

