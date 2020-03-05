# Why
Originally, we used Django version 1.11.17. Now, we upgrade to version 3.0.4.
When you are upgrading, you will have some problem. Now, follow us and step by step.

## Virtual Environment
old: `$ source ~/pyEnv/Django1.11.17/bin/activate`<br>
new: `$ source ~/pyEnv/`**`Django3.0.4`**`/bin/activate`

### 1.How to get a new virtual Environment
`$ cd ~/pyEnv`<br>
`$ virtualenv Django3.0.4`<br>

_Now, you got a new directory. Just activate the new VirtualEnv_<br>

`$ source ~/pyEnv/Django3.0.4/bin/activate`<br>
`(Django3.0.4)$ `<br>

_This command line is what you watch in your terminal now. That means you built a new virtual environment successfully._

### 2.Modified the related file
First, you can execute the command `$ python manage.py runserver`. But you will see error on your screen.
Something like **mysqlclient 1.3.13 or newer is required; you have 0.9.3** at the bottom line.<br>

Now, you can use `$ pip list` to check your **mysqlclient** version. If your version is 0.9.3, that means you have to upgrade. But if you had the version 1.3.13 or newer, that means the problem is not here.<br>

Perhaps, you can get a correct result through the modified some files of the following.<br>

First, go to find your virtual environment directory path. Like me:<br>
This is my path of mine. `~/pyEnv/Django3.0.4/lib/python3.7/site-packages/django/db/backends/mysql`<br>

Then you can find a file named **base.py**. You are right.

Open it(**base.py**) and search for:<br>
**`version = Database.version_info`**<br>

Here you will see this:<br>
> version = Database.version_info<br>
> if version < (1, 3, 13):<br>
> &nbsp;&nbsp;&nbsp;&nbsp;raise ImproperlyConfigured('mysqlclient 1.3.13 or newer is required; you have %s.' % Database.\_\_version\_\_)<br>

put a **pass** into the comment line, and comment out the original line inside it.<br>
Now, it will seen like this.<br>

> version = Database.version_info<br>
> if version < (1, 3, 13):<br>
> &nbsp;&nbsp;&nbsp;&nbsp;**pass**<br>
> &nbsp;&nbsp;&nbsp;&nbsp;#raise ImproperlyConfigured('mysqlclient 1.3.13 or newer is required; you have %s.' % Database.\_\_version\_\_)<br>

## Run Server
Finished the modified, you can try to run server.<br>
`$ python manage.py runserver`