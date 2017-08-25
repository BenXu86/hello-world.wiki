# 一：FAB支持的认证类型
### Database：用户名和密码样式，从数据库查询匹配。 密码在数据库中保持散列。
### Open ID ：使用用户的电子邮件字段在Gmail，Yahoo等上进行身份验证
### LDAP:对LDAP服务器进行身份验证，如Microsoft Active Directory。
### REMOTE_USER:读取REMOTE_USER Web服务器environ var，并验证它是否被框架用户表授权。 当服务器（Apache，Nginx）配置为使用kerberos时，网络服务器负责对用户进行身份验证，对Intranet站点有用，不需要用户在F.A.B.上使用用户名和密码进行登录。
### OAUTH:使用OAUTH进行身份验证
# 二：基于角色 Role Based
### 每个用户都有多个role，而role拥有视图和菜单的权限，因此用户对视图和菜单具有权限。
### 有两个特殊的role：
1：Admin Role:框架将会将视图和菜单上的所有现有权限分配给此角色，默认这个角色是仅针对经过身份验证的用户。\
2：Public Role:这是非验证用户的特殊角色，您可以将视图和菜单的所有权限分配给此角色，并且每个人都将访问您的应用程序的特定部分。
# 三：权限
框架通过“检查”代码为您自动创建您的视图或菜单上所有可能的现有权限。\
每次你创建一个新的View时，框架会自动的创建下列权限：\
can list\
can show\
can add\
can edit\
can delete\
can download\
这些基本权限将与您的视图相关联，因此，如果创建名为“MyModelView”的视图，则可以将任何角色分配给这些权限：\
can list on MyModelView\
can show on MyModelView\
can add on MyModelView\
can edit on MyModelView\
can delete on MyModelView\
can download on MyModelView\
如果您通过@expose装饰器通过一些公开的方法来扩展视图，并且要保护它，请使用@has_access装饰器,例如:
```
class MyModelView(ModelView):
    datamodel = SQLAInterdace(Group)

    @has_access
    @expose('/mymethod/')
    def mymethod(self):
        # do something
        pass
```
框架会根据你的方法名创建以下权限：\
can mymethod on MyModelView\
您可以通过一个权限聚合一些方法，这样可以简化安全配置，如果不需要对一组方法进行细粒度的权限，则可以使用@permission_name装饰器。
# 四：自动清理
您的所有权限和视图都将自动添加到后端并与“admin”角色相关联。 这同样适用于删除它们。 但是，如果更改视图或菜单的名称，框架将向后端添加新的Views和菜单名称，但不会删除旧的。 它将在安全模型上生成不必要的名称，基本上是垃圾。 要清除它们，使用security_cleanup方法。例如:
```
appbuilder.add_view(GroupModelView, "List Groups", category="Contacts")
appbuilder.add_view(ContactModelView, "List Contacts", category="Contacts")
appbuilder.add_separator("Contacts")
appbuilder.add_view(ContactChartView, "Contacts Chart", category="Contacts")
appbuilder.add_view(ContactTimeChartView, "Contacts Birth Chart", category="Contacts")

appbuilder.security_cleanup()
```
# 五：审核 Auditing
所有用户的创建和修改都经过审核。 在每个用户的展示细节上，您可以检查谁创建了用户，何时以及谁最后更改了它。\
(在官方文档中使用的SQLAIchermy，我们用的SQLite，在此不再赘述)
# 六：配置验证方法 Authentication Methods
在config.py中配置导入身份验证方法的常量并通过AUTH_TYPE选择类型
```
from flask_appbuilder.security.manager import AUTH_OID, \
                                          AUTH_REMOTE_USER, \
                                          AUTH_DB, AUTH_LDAP, \
                                          AUTH_OAUTH
AUTH_TYPE = AUTH_DB
```
此外，你可以自定义admin和public的内置角色名称
```
AUTH_ROLE_ADMIN = 'My Admin Role Name'
AUTH_ROLE_PUBLIC = 'My Public Role Name'
```
最后，你可以允许用户进行自我注册
```
AUTH_USER_REGISTRATION = True
AUTH_USER_REGISTRATION_ROLE = "My Public Role Name"
```
这些设置可以应用于所有的身份验证方法。 当您使用fabmanager命令行创建第一个管理员用户时，将使用config.py中定义的身份验证方法对该用户进行身份验证。
## 方法一：数据库认证 Authentication: Database
数据库认证类型是最简单的一种，它根据您的数据库中保存的用户名和散列密码字段对用户进行身份验证。\
管理员可以创建具有密码的用户，用户可以更改其密码。 这一切都是使用UI完成的。
## 方法二：openID认证 Authentication: OpenID
此验证方法使用Flask-OpenID。 所有配置都使用OPENID_PROVIDERS键在config.py上完成，只需从列表中添加或删除要启用的提供程序。例如:
```
AUTH_TYPE = AUTH_OID
OPENID_PROVIDERS = [
    { 'name': 'Yahoo', 'url': 'https://me.yahoo.com' },
    { 'name': 'AOL', 'url': 'http://openid.aol.com/<username>' },
    { 'name': 'Flickr', 'url': 'http://www.flickr.com/<username>' },
    { 'name': 'MyOpenID', 'url': 'https://www.myopenid.com' }]
```
每个列表条目都是一个可读的OpenID名称和它的url，如果url需要用户名，只需使用<username>添加它。 此方法的登录模板将提供一个文本框，供用户提供其用户名。\
F.A.B. 将要求OpenID中的“电子邮件”，如果此电子邮件属于您的应用程序中的某个用户，则他/她将成功登录。
## 方法三：LDAP认证 Authentication: LDAP
此方法将根据LDAP服务器验证用户的凭据。 使用此方法无需用户注册，非常简单，因为MSFT AD只需定义LDAP服务器：
```
AUTH_TYPE = AUTH_LDAP
AUTH_LDAP_SERVER = "ldap://ldapserver.local"
AUTH_LDAP_USE_TLS = False
```
对于OpenLDAP，或者如果您需要/首先绑定查询LDAP用户，则使用用户名搜索LDAP服务器并绑定到它（使用用户提供的密码）：
```
AUTH_TYPE = AUTH_LDAP
AUTH_LDAP_SERVER = "ldap://ldapserver.local"
AUTH_LDAP_USE_TLS = False
AUTH_LDAP_SEARCH = "dc=domain,dc=local"
AUTH_LDAP_BIND_USER = "CN=Query User,OU=People,dc=domain,dc=local"
AUTH_LDAP_BIND_PASSWORD = "password"
```
对于MSFT AD用户将使用属性“userPrincipalName”进行身份验证，因此用户名将为“someuser@somedomail.local”形式。 自1.6.1以来，您可以使用新的配置将所有域设置为一定的默认值，这将允许用户使用'someuser'设置进行身份验证：
`AUTH_LDAP_APPEND_DOMAIN = 'somedomain.local'`
### 使用用户自己注册时，可以使用以下配置以进一步配置：
AUTH_LDAP_UID_FIELD: 默认为“uid”将用于搜索LDAP服务器上的用户。 对于MSFT AD，您可以将其设置为“userPrincipalName”\
AUTH_LDAP_FIRSTNAME_FIELD: 默认为“givenName”将使用MSFT AD属性在db上注册first_name。\
AUTH_LDAP_LASTTNAME_FIELD: 默认为'sn'将使用MSFT AD属性在db上注册last_name。\
AUTH_LDAP_EMAIL_FIELD:默认为“mail”将使用MSFT AD属性在db上注册电子邮件。 如果此属性为null，框架将注册<username +'@ email.notfound'>。\
**AUTH_LDAP_SEARCH: 使用自用户注册时必须设置。**
## 方法四：OAuth认证 Authentication: OAuth
使用此方法，可能会用到提供商的API，因为你可能会向用户申请管理用户账户的权限。所以你可以发送tweets，在用户的facebook上张贴，检索用户的链接资料等。\
要使用OAuth，您需要安装Flask-OAuthLib。\
提供一个example:\
https://github.com/dpgaspar/Flask-AppBuilder/tree/master/examples/oauth
### 使用config.py配置OAUTH_PROVIDERS与oauth providers的列表，请注意，remote_app密钥仅仅是flask-oauthlib的配置：
```
AUTH_TYPE = AUTH_OAUTH

OAUTH_PROVIDERS = [
    {'name':'twitter', 'icon':'fa-twitter',
        'remote_app': {
            'consumer_key':'TWITTER KEY',
            'consumer_secret':'TWITTER SECRET',
            'base_url':'https://api.twitter.com/1.1/',
            'request_token_url':'https://api.twitter.com/oauth/request_token',
            'access_token_url':'https://api.twitter.com/oauth/access_token',
            'authorize_url':'https://api.twitter.com/oauth/authenticate'}
    },
    {'name':'google', 'icon':'fa-google', 'token_key':'access_token',
        'remote_app': {
            'consumer_key':'GOOGLE KEY',
            'consumer_secret':'GOOGLE SECRET',
            'base_url':'https://www.googleapis.com/oauth2/v2/',
            'request_token_params':{
              'scope': 'email profile'
            },
            'request_token_url':None,
            'access_token_url':'https://accounts.google.com/o/oauth2/token',
            'authorize_url':'https://accounts.google.com/o/oauth2/auth'}
    }
]
```
这需要一个小的解释，你基本上有五个特殊的键：\
name:provider的名字。你可以选择任何你想要的。但当你选择“twitter”，“google”，“github”，“linkedin”时框架会有自己的内置逻辑来检索user的信息。\
icon:提供商(provider)的图标\
token_key:该提供商使用的令牌密钥名称，谷歌和github使用'access_token'，twitter使用'oauth_token'，这是默认值。\
token_secret:令牌密钥名称，默认为'oauth_token_secret'

用户对应用程序进行身份验证并授予访问权限后，框架将检索有关用户，用户名和电子邮件的信息。 此信息将与内部用户（用户模型上的用户记录）一起检查，首先通过电子邮件用户名。\
要覆盖/自定义从oauth中检索的用户信息，您可以创建自己的方法，如下所示：
```
@appbuilder.sm.oauth_user_info_getter
def my_user_info_getter(sm, provider, response=None):
    if provider == 'github':
        me = sm.oauth_remotes[provider].get('user')
        return {'username': me.data.get('login')}
    else:
        return {}
```
使用oauth_user_info_getter装饰器装饰你的方法，让你的方法接收确切的参数，就像这个例子一样。然后return一个包含着检索到的用户信息的dictionary。**字典键必须和user model的列有相同名称。**你的方法会在用户在OAuth provider上验证你的应用之后调用，并且会接收到如下内容： sm是F.A.B的SecurityManager类,provider是你配置该提供商的名称的字符串，response是响应

# 六：自定义安全 Custom Security
如果你不想用框架提供的方法，你可以自己去定义。AppBuilder有一个新的可选初始化参数，您可以在其中传递自己的自定义SecurityManager。如果要将操作添加到用户列表中，可以通过简单的方式进行操作。
## 1：首先，创建一个security.py并添加如下代码：
```
from flask import redirect
from flask_appbuilder.security.views import UserDBModelView
from flask_appbuilder.security.sqla.manager import SecurityManager
from flask_appbuilder.actions import action


class MyUserDBView(UserDBModelView):
    @action("muldelete", "Delete", "Delete all Really?", "fa-rocket", single=False)
    def muldelete(self, items):
        self.datamodel.delete_all(items)
        self.update_redirect()
        return redirect(self.get_redirect())


class MySecurityManager(SecurityManager):
    userdbmodelview = MyUserDBView
```
## 2:在__init__.py中用你自己的Security类初始化APP builder
`appbuilder = AppBuilder(app, db.session, security_manager_class=MySecurityManager)`
F.A.B. 对每个身份验证方法使用不同的用户视图\
UserDBModelView - for database auth method\
UserOIDModelView - for Open ID auth method\
UserLDAPModelView - for LDAP auth method\
你也可以自己从头创建自己的ModelView，但很麻烦，估计也用不到，在此不再赘述。

# 七：扩展用户模型 Extending the User Model
你可以用额外的列来扩展你的User Model
## 1：在models.py中用一个类继承user model
```
from flask_appbuilder.security.sqla.models import User
from sqlalchemy import Column, Integer, ForeignKey, String, Sequence, Table
from sqlalchemy.orm import relationship, backref
from flask_appbuilder import Model

class MyUser(User):
    extra = Column(String(256))
```
## 2：创建一个新的py(sec_view.py)并定义一个新的View
```
from flask_appbuilder.security.views import UserDBModelView
from flask_babelpkg import lazy_gettext

class MyUserDBModelView(UserDBModelView):
    """
        View that add DB specifics to User view.
        Override to implement your own custom view.
        Then override userdbmodelview property on SecurityManager
    """

    show_fieldsets = [
        (lazy_gettext('User info'),
         {'fields': ['username', 'active', 'roles', 'login_count', 'extra']}),
        (lazy_gettext('Personal Info'),
         {'fields': ['first_name', 'last_name', 'email'], 'expanded': True}),
        (lazy_gettext('Audit Info'),
         {'fields': ['last_login', 'fail_login_count', 'created_on',
                     'created_by', 'changed_on', 'changed_by'], 'expanded': False}),
    ]

    user_show_fieldsets = [
        (lazy_gettext('User info'),
         {'fields': ['username', 'active', 'roles', 'login_count', 'extra']}),
        (lazy_gettext('Personal Info'),
         {'fields': ['first_name', 'last_name', 'email'], 'expanded': True}),
    ]

    add_columns = ['first_name', 'last_name', 'username', 'active', 'email', 'roles', 'extra', 'password', 'conf_password']
    list_columns = ['first_name', 'last_name', 'username', 'email', 'active', 'roles']
    edit_columns = ['first_name', 'last_name', 'username', 'active', 'email', 'roles', 'extra']
```
## 3:创建一个新的py（sec.py）并创建一个你自己的SecurityManager类以覆盖User的Model和View
```
from flask_appbuilder.security.sqla.manager import SecurityManager
from .sec_models import MyUser
from .sec_views import MyUserDBModelView

class MySecurityManager(SecurityManager):
    user_model = MyUser
    userdbmodelview = MyUserDBModelView
```
注意你现在用的是AUTH_DB，如果你用其它的，覆盖以下方法：\
AUTH_DB override userdbmodelview\
AUTH_LDAP override userldapmodelview\
AUTH_REMOTE_USER override userremoteusermodelview\
AUTH_OID override useroidmodelview\

## 4:告诉FAB使用你的SecurityManager
只需在__init__.py中修改对AppBuilder的初始化
```
from flask import Flask
from flask_appbuilder import SQLA, AppBuilder
from flask_appbuilder.menu import Menu
from .sec import MySecurityManager

app = Flask(__name__)
app.config.from_object('config')
db = SQLA(app)
appbuilder = AppBuilder(app, db.session, menu=Menu(reverse=False), security_manager_class=MySecurityManager)

from app import views
```











