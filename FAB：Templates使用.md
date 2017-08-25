# 一：CSS和JavaScript
## 1：在templates文件夹下创建你的html文件
## 2：在你的html文件中使用head_css引用css，head_js引用javascript
`  {% extends 'appbuilder/baselayout.html' %}`

`{% block head_css %}`\
    `{{ super() }}`\
    `<script src="{{url_for('static',filename='css/your_css_file.css')}}"></script>`\
`{% endblock %}`

`{% block head_js %}`\
    `{{ super() }}`\
    `<script src="{{url_for('static',filename='js/your_js_file.js')}}"></script>`\
`{% endblock %}`
### 如果你想在templates的末尾引用你的javascript文件，用tail_js
`{% block tail_js %}`
    `{{ super() }}`\
    `<script src="{{url_for('static',filename='js/your_js_file.js')}}"></script>`\
`{% endblock %}`
### 最后告诉框架使用它，而不是默认的基本模板，当在__init__.py上初始化时使用base_template参数：
`appbuilder = AppBuilder(app, db.session, base_template='mybase.html')`
# 二：导航栏Navigation Bar
## 1:在你的html中加入如下代码
`{% extends 'appbuilder/baselayout.html' %}`

`{% block navbar %}`\
    `<div class="navbar" role="navigation">`\
       `<div class="container">`\
            `<div class="navbar-header">`\
                    `....`\
            `</div>`\
            `<div class="navbar-collapse collapse">`\
                    `....`\
            `</div>`\
       `</div>`\
    `</div>`\
`{% endblock %}`
## 2:在__init__.py中告诉框架你的修改
`appbuilder = AppBuilder(app, db.session, base_template='mybase.html')`

## 3:仅仅覆盖导航栏的最佳方法是覆盖框架中的现有模板。 您可以随时使用任何模板。 有两个很好的候选人：
/templates/appbuilder/navbar_menu.html:\
/templates/appbuilder/navbar_right.html:

# 三：利用Extends和Block不停的搞来搞去
## extends + html的路径，是将该网页继承某一网页，之后你可以在Jinja2语法中(即俩大括号)利用block重写或调用父html的内容
### 例如，在一个html中写入：
`{% extends "appbuilder/general/model/list.html" %}`\
    `{% block list_search scoped %}`\
        `{{ super() }}`\
        `This Text will show after the search widget`\
    `{% endblock %}`

