<p align="center"><img src='https://www.shareicon.net/download/2015/11/13/671320_people_512x512.png' width=150 height=100/></p>

### Setting up Larabot
Get your Discord Token and Google Custom Search API Key & place in `<insert key here>`

```python 
from lib import config as configureThe

def token():
    token = '<insert key here>'
    return token

def googleKey():
    this = '<insert key here>'
    return this
```

Add what current roles on your server can access `admin` capabilities.

```python
def modAuthority(message):
    approvedRoles = ['<add role name>', '<add role name>']
    for role in message.server.roles:
        for approved in approvedRoles:
            if approved == role.name:
                return True
```

### Configure your commands & Channels

- Setup what you want your channel to be to manage roles, the bot will only listen in that channel. 
- Setup your commands for server management

```Python
def roleChannel():
    this = '<set this up>'
    return this

def anonChannel():
    this = '<set this up>'
    return this

def anonCommand():
    this = '<set this up>'
    return this

def helpCommand():
    this = '<set this up>'
    return this

def googleResultCount():
    this = <insert number [recommend 3-5]>
    return this

def googleCommand():
    this = '<set this up>'
    return this

def addRoleCommand():
    this = '<set this up>'
    return this

def removeRoleCommand():
    this = '<set this up>'
    return this

def showRoleCommand():
    this = '<set this up>'
    return this

def kickCommand():
    this = '<set this up>'
    return this
```