#Welcome to the git-branching-model-example wiki!

## Git branching model seminar
- feature 
- release
- rebase/merge
- resolve conflict
- hot fix

### Initialization

Install git-flow tool
`brew install git-flow-avh`

Clone project
`git clone https://github.com/phunguyenquang/git-branching-model-example.git`

`git flow init`
This will automatically create `develop` branch and checkout `develop` branch also.

### Feature branch - initialize-django-project
Create new feature branch to initialize Django project
`git flow feature start initialize-django-project`

Initialize Django project 
	+ Create virtual environment
	`virtualenv env`
	+ activate virtual environment
	`source env/bin/activate`
	+ install Django
	`pip install django`
	+ create Django project
	`django-admin startproject rest-framework`

### Feature branch - start-api-app
Start api app
	+ Create new feature branch
`git flow feature start start-api-app`
	+ Start api app
```cd rest_framework_project/
python manage.py startapp api
git commit```
	+ Add api app to settings.py
<code block>

### Feature branch - rest-framework
Add rest_framework to Django project
	+ Create new feature branch
`git flow feature start rest-framework`
	+ Install Django rest framework
`pip install djangorestframework`	
	+ Add rest_framework app to settings.py

### Feature branch - finish start-api-app
Finish start api app branch
`git flow feature finish start-api-app`

### Feature branch - finish rest-framework. Rebase & resolve conflict
Finish rest_framework branch
+ Rebase develop branch
`git rebase develop`
+ Finish 
`git flow feature finish rest_framework`

### Release branch
- Release version 0.1
	+ Create new release branch
`git flow release start v0.1`
	+ Create new Device model 
<code block>
	+ Finish release
`git flow release finish v0.1`

### Hotfix branch
- Create hotfix branch for adding `osVersion` to `Device` model
`git flow hotfix start os-version`
- Add OS version to Device model
<code block>
- Finish hotfix
`git flow hotfix finish os-version`
