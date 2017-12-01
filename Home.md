## Git branching model seminar
- feature 
- release
- rebase/merge
- resolve conflict
- hot fix

### Initialization

Install git-flow tool <br/>
`brew install git-flow-avh`

Clone project<br/>
`git clone https://github.com/phunguyenquang/git-branching-model-example.git`

`git flow init`<br/>
This will automatically create `develop` branch and checkout `develop` branch also.

### Feature branch - initialize-django-project
Create new feature branch to initialize Django project <br/>
`git flow feature start initialize-django-project`

Initialize Django project <br/>
- Create virtual environment<br/>
`virtualenv env`
- activate virtual environment<br/>
`source env/bin/activate`
- install Django<br/>
`pip install django`
- create Django project<br/>
`django-admin startproject rest-framework`

### Feature branch - start-api-app
Start api app
+ Create new feature branch<br/>
`git flow feature start start-api-app`
+ Start api app<br/>
```
cd rest_framework_project/
python manage.py startapp api
git commit
```
+ Add api app to settings.py<br/>
-code block-

### Feature branch - rest-framework
Add rest_framework to Django project
+ Create new feature branch<br/>
`git flow feature start rest-framework`
+ Install Django rest framework<br/>
`pip install djangorestframework`	
+ Add rest_framework app to settings.py

### Feature branch - finish start-api-app
Finish start api app branch<br/>
`git flow feature finish start-api-app`

### Feature branch - finish rest-framework. Rebase & resolve conflict
Finish rest_framework branch
+ Rebase develop branch<br/>
`git rebase develop`
+ Finish rest_framework <br/>
`git flow feature finish rest_framework`

### Release branch
Release version 0.1
+ Create new release branch <br/>
`git flow release start v0.1`
+ Create new Device model <br/>
-code block-
+ Finish release<br/>
`git flow release finish v0.1`

### Hotfix branch
- Create hotfix branch for adding `osVersion` to `Device` model<br/>
`git flow hotfix start os-version`
- Add OS version to Device model<br/>
-code block-
- Finish hotfix<br/>
`git flow hotfix finish os-version`
