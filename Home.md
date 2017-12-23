## Git branching model seminar
Git branching model using `git-flow` tool
- feature 
- release
- rebase/merge
- resolve conflict
- hotfix

## Initialization

Install *git-flow* tool by Homebrew <br/>
`brew install git-flow-avh`
<br/><br/>
Create new project on any git repository site (github, bitbucket, gitlab...), clone the project and move to the project.
<br/><br/>
Initialize *git-flow* tool <br/>
`git flow init`<br/>
This will automatically create `develop` branch and checkout `develop` branch also.

## Feature branch *initialize-django-project*
Create new feature branch to initialize Django project <br/>
`git flow feature start initialize-django-project`

#### Initialize Django project 
- Create virtual environment<br/>
`virtualenv env`
- Activate virtual environment<br/>
`source env/bin/activate`
- Install Django<br/>
`pip install django`
- Create Django project<br/>
`django-admin startproject rest_framework`

#### Finish branch
```
git add .
git commit -m "Add django project"
git flow feature finish initialize-django-project
```

## Feature branch *start-api-app*
Create a api app inside django project.

Create new feature branch<br/>
`git flow feature start start-api-app`
<br/><br/>
Start api app<br/>
```
cd rest_framework/
python manage.py startapp api
```
<br/>
Add api app to settings.py

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'api',
]
```

Commit current code and leave it there for later merging, checkout develop branch
```
git commit -a -m "Add api app to django project"
git checkout develop
```

## Feature branch *add-rest-framework*
Add rest_framework to Django project

Create new feature branch<br/>
`git flow feature start add-rest-framework`
<br/><br/>
Install Django rest framework<br/>
`pip install djangorestframework`	
<br/>
Add rest_framework app to settings.py
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
]
```

Commit current code and leave it there for later merging, checkout develop branch<br/>
```
git add .
git commit -m "Add rest framework to django project"
git checkout develop
```

## Finish feature branch *start-api-app*
Finish start api app branch<br/>
`git flow feature finish start-api-app`

## Finish feature branch *add-rest-framework*

#### Rebase develop branch
```
git checkout feature/add-rest-framework
git rebase develop
```
After this command, there will be conflict in settings.py because 2 apps are configurations in different branches.
To deal with this, simply choose both and go head
```
git add .
git rebase --continue
```

#### Finish add-rest-framework branch
`git flow feature finish add-rest-framework`

## Release branch
Now, it's able to release first version (v0.1)
#### Create new release branch
`git flow release start v0.1`

#### Modify the code on release branch
Here, we need to create Device model before release

Create new Device model in api/models.py <br/>
```python
from django.db import models

class Device(models.Model):
    uuid = models.CharField(max_length=255, primary_key=True)
```
#### Finish release
```
git commit -a -m "Add device model to api app"
git flow release finish v0.1
```

## Hotfix branch
Device model also needs add its name and it's needed to fix in production.
So hotfix is appropriate to use.

#### Create hotfix branch
`git flow hotfix start add-os-version`

#### Add OS version to Device model
```python
class Device(models.Model):
    uuid = models.CharField(max_length=255, primary_key=True)
    os_version = models.CharField(max_length=255)
```

#### Finish hotfix
```
git commit -a -m "Add OS version to device model"
git flow hotfix finish add-os-version
```
