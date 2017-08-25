# 一：flask执行流程：
   ### 1：用户通过url地址访问，在flask中通过route找到对应该url的函数，执行该函数绑定的函数。
   ### 2：通过redirect(url_for('String'))执行其他被绑定的函数，或者通过render_template('xxx.html',parameters=xxx...)打开html。
   ### 3：在html中同样通过url_for()执行函数。
# 二：flask安装流程
  ## 1:先安装virtualenv
 `sudo pip install virtualenv` 
### 如果是ubuntu，执行
`sudo apt-get install python-virtualenv`
 ## 2:建一个项目，在项目中引入资源文件,并激活
` mkdir myproject`
 `cd myproject`
 `virtualenv venv`
 `. venv/bin/activate`
### 其实你不执行最后一句我觉着也无所谓。我就是在eclipse上做的例子
## 3：下载Flask
`pip install Flask`


Flask快速入门学习网站：\
http://iyiming.me/2015/03/14/flask-web-01/