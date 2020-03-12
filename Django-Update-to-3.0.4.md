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

# Windows的Django更新問題 : 
django1.11.17更新為django3.0.4<br>
一開始於cmd用pip install django==3.0.4<br>
會成功安裝，但是runserver會有以下三種錯誤:<br>
1.因為版本不同而有的path error<br>
2.跟Mac一樣的ImproperlyConfigured: mysqlclient 1.3.13 or newer is required<br>
3.error: Microsoft Visual C++ 14.0 is required. Get it with "Microsoft Visual C++ Build Tools"<br>
首先，到Microsoft 下載頁面 https://visualstudio.microsoft.com/downloads/<br>
下載Microsoft Build Tools和Visual Studio，在Visual Studio的安裝畫面有很多語言選項，
如python、C、C++等等，記得不要點選python，他會覆蓋你原本的python，點選"使用C++的桌面開發"，右方的詳細選用元件只選
"MSVC v142 - VS 2019 C++ x64/x86 建置工具"、"Windows 10 SDK (10.0.18362.0)"和"適用於最新 v142 建置工具的 C++ ALT "這三項，<br>
(ps:右方的詳細選用元件共21項，只要以上三個就好，全選安裝需21.57G，非常浪費空間，這三項只要2.5G)
安裝完重開機能解決第三個錯誤。<br>
接著到自己的安裝檔找base.py檔，我的在<br>
C:\Users\信綸\AppData\Local\Programs\Python\Python37\Lib\sitepackages\django\db\backends\mysql<br>
目錄下(僅供參考，看個人安裝python時選哪裡有所不同)，<br>
接著打開它，後面的步驟和Mac很像，35到37行為:<br>
version = Database.version_info<br>
if version < (1, 3, 13):<br>
&nbsp;&nbsp;&nbsp;&nbsp;raise ImproperlyConfigured('mysqlclient 1.3.13 or newer is required; you have %s.' % Database.__version__)<br>
將後兩行註解掉，變成:<br>
version = Database.version_info<br>
#if version < (1, 3, 13):<br>
&nbsp;&nbsp;&nbsp;&nbsp;#raise ImproperlyConfigured('mysqlclient 1.3.13 or newer is required; you have %s.' % Database.__version__)<br>
再看看pip list有沒有少東西，<br>
(和requirements.txt比較，有少的話在online_exam目錄下執行pip install -r requirements.txt)<br>
如果沒少，執行py manage.py runserver 8000就正常了