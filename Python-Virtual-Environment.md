# Why Use？(virtualEnv)
When user developed application, usually be adviced to use virtual environment to proceed development.
But, what is virtual environment? Virtual environment is an independence development environment.
It isolates the interdependence of the different projects in development.
Each project can have its own version of Python and individual required packages, even if they run on the same machine without affecting.
And **`virtualenv`** is the one of the packages in common use.

***

# Install & Setup
**`install virtualenv`** -> **`build environment`** -> **`activate & install packages`** -> **`deactivate`**

## Step 1: Install
If you had installed compile environment, and you can use pip3 or pip directly.
But first, advice to upgrade your version of pip, then you can enter the command in command line to upgrade version automatically.<br>
**$ pip3 install upgrade pip**<br><br>

Now, you can see what you installed by pip, including package name and its version. The command is:<br>
**$ pip3 list**<br><br>

Then, we can start to install the **`virtualenv`** package.<br>
**$ pip3 install virtualenv**<br><br>

When you see the hint sentence such like **'Successfully installed virtualenv-16.7.7'** that means you had done.

## Step 2: Build
Next step, build yourself virtual environment. Build a directory `~$(macOS)`, `C:\>(Windows)` named **pyEnv**.
Enter the command under this directory, and build a virtual environment named **'Django-1.11.17'**.<br>
**(macOS)   pyEnv$ virtualenv Django-1.11.17**<br>
**(Windows) C:\pyEnv> virtualenv Django-1.11.17**<br><br>

Then, when you see the message **'Installing setuptools, pip, wheel…done.'** that means you had built your own virtual environment.

## Step 3: Activate
Next, we can start to use virtual environment.<br>
> (macOS)<br>
pyEnv$ source Django-1.11.17/bin/activate<br>
(Django-1.11.17) pyEnv$ 

> (Windows)<br>
C:\pyEnv> .\Django-1.11.17/Scripts/activate.bat<br>
(Django-1.11.17) C:\pyEnv>

When you see (Django-1.11.17) in front of the command line, that means you have get into the virtual environment. Now, you can start to install packages what you need.

Step 4: Deactivate
It is easy to deactivate, only enter **deactivate**
> (macOS)<br>
(Django-1.11.17) pyEnv$ deactivate<br>
pyEnv$ 

> (Windows)<br>
(Django-1.11.17) C:\pyEnv> deactivate<br>
C:\pyEnv>

***

# Conclusion
Virtual Environment can install and run the required packages independently, which can avoid the situation that different projects affect each other due to the necessary of different versions of the environment. This is important to user also useful. However, **`virtualenv`** is one of the many suites that can be used to create virtual environment in Python. Very useful, and it is also usually be used to create by user.