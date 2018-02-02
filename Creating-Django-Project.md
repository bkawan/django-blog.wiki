### We will be making very simple blog/cms app

#### 1. Create a new Django Project
    $ django-admin startproject blog

#### Let look at folder starproject **blog**

   ![startproject](https://i.imgur.com/RyEHNqn.png)

#### 2. Go to blog Directory and lets run server
     $ cd blog

     $ python manage.py runserver

You will see some like below

![python manage.py runserver](https://i.imgur.com/Q4CKpw0.png)

###### 3 Lets migrate 
     $ python manage.py migrate

You could see something similar to following

![migrate](https://i.imgur.com/BAbfAdg.png)

This will create a tables in our database


#### Creating the Post app.

  `django-admin startapp post`

That’ll create a directory post, which is laid out like this:

![post directory](https://i.imgur.com/aJu7Tlm.png)

***
### 4.  Lets tell our project that the **post** app is installed 

###### Open blog/blog/settings.py and add post in INSTALLED_APPS 

```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'post'
]
```


#### 5. Now Lets Create Model for **Post** and **Post Category**
######  open blog/post/models.py and add the following code.

```

from django.contrib.auth import get_user_model
from django.db import models

User = get_user_model()


class Category(models.Model):
    title = models.CharField(max_length=255)

    def __str__(self):
        return self.title


# Create your models here.
class Post(models.Model):
    author = models.ForeignKey(User, on_delete=models.SET_NULL, null=True, blank=True)
    title = models.CharField(max_length=255)
    body = models.TextField()
    image = models.ImageField(upload_to='upload/images/posts/', null=True, blank=True)
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title

```
#### 6 Lets add media path for our uploaded images 

###### Open blog/settings.py and add following code at the end of the file

```
MEDIA_URL = "/media/"
MEDIA_ROOT = os.path.join(BASE_DIR,'media/')
```
#### 7 . Since We have image field, Let's install Pillow first. Cannot use ImageField because Pillow is not installed.
     $ pip install Pillow
#### 7. Lets create database table by doing migrations and migrate
```
$ python manage.py makemigrations
```
##### You could see something like this below.
![makemigraitons](https://i.imgur.com/M0v5Pwt.png)

```
$ python manage.py migrate
```
#### You could see something like this below

![migrate](https://i.imgur.com/hWERi5E.png)

#### 8. Creating an admin user
    $ python manage.py createsuperuser

You could see something like below
![djangoadmin](https://i.imgur.com/EbIa7NW.png)

#### 9. Let's Make the **post**  app modifiable in the admin. Open blog/post/admin.py and registers **Post** and **Category** Model

```
from django.contrib import admin

# Register your models here.
from .models import Post, Category

admin.site.register(Category)
admin.site.register(Post)
```

#### 10 Let login to django admin panel http://localhost:8000/admin/
##### Enter username and password you have created earlier.

##### You could see something like below.

![Imgur](https://i.imgur.com/xQ9Bmcu.png)


#### 11 Lets See Admin Section. You can see nice admin panel like below.
##### You can see Post and Category model we have created along with default Users, and Group provided by Django.
![Imgur](https://i.imgur.com/4wUrJK7.png)


#### 12 Lets open Users Section , You can see user you have created

![Imgur](https://i.imgur.com/Q7w7a66.png)


***

#### 13 Lets open Category and add Some category

###### You can click on **Add Category** and then Type some category and click on **Save and add another**

![Imgur](https://i.imgur.com/Yb88AYd.png)

![Imgur](https://i.imgur.com/DAT3m37.png)

***

#### 14 Lets open Post Model and add some posts
###### You can click on **Add Post** and then fill up some form  and click on **Save and add another**

![Imgur](https://i.imgur.com/fwFUr84.png)

##### I have added three posts here

![Imgur](https://i.imgur.com/99iC3Po.png)

***

#### 15 Now We need a list of all posts in our homepage and when we click on post we need to show detail of that post.

###### Open blog/post/views.py and add the following code

```
# Create your views here.
from django.views.generic import ListView, DetailView

from post.models import Post


class LandingPage(ListView):
    template_name = 'post/landing.html'
    model = Post
    ordering = ['-created_at']



class PostDetail(DetailView):
    template_name = 'post/detail.html'
    model = Post

```
###### We have created django views for Post List and Post Detail. It is Simple isn't it.

ListView - Given by Django Which will give all list for given model here Post

DetailView - Given By Django Which will give detail page of post id

***

### Frontend Stuff

#### 16 Lets create landing.html and detail.html in blog/post/templates/post/
     blog/post/templates/post/landing.html

     blog/post/templates/post/detail.html

#### 17 Landing Page/ Home Page
##### open blog/post/templates/post/landing.html and add following code

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Quick Blog</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/css/bootstrap.min.css">
    <script src="https://code.jquery.com/jquery-3.1.1.slim.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tether/1.4.0/js/tether.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/js/bootstrap.min.js"></script>
</head>
<body>

<div class="container">
    <h3 class="text-primary py-2">Quick Blog</h3>
</div>

<nav class="navbar navbar-toggleable-md bg-inverse">
    <div class="container">
        <a class="navbar-brand text-white" href="/">Home</a>
    </div>
</nav>

<div class="container">
    <div class="row py-2">
        <div class="col-md-12">
            {% for object in object_list %}
                <div class="card mb-2 mx-0">
                    <div class="media p-2">
                        <img class="d-flex mr-3"
                             src="{{ object.image.url }}"
                             alt="{{ object.title }}"
                             height="180"
                             width="260">
                        <div class="media-body">
                            <h3 class="mt-0">
                                <a href="{% url 'post_detail' object.id %}">{{ object.title }}</a>
                            </h3>
                            <p>By <strong>{{ object.author }} </strong>
                                on <strong>{{ object.category }}</strong>
                                Posted at: <strong>{{ object.created_at|timesince }} ago</strong>
                            </p>
                            <p>{{ object.body|truncatechars:'400' }}</p>
                            <p class="float-right p-0 m-0 pr-2">
                                <a href="{% url 'post_detail' object.id %}"
                                   class="btn btn-outline-success">
                                    Read more..
                                </a>
                            </p>
                        </div>
                    </div>
                </div>
            {% endfor %}
        </div>
    </div>
</div>

<div id="footer" class="bg-inverse text-white text-center py-2">
    Copyright @ Quick Blog {% now 'Y' %}
</div>

</body>
</html>
```

#### 18 Detail Page
#####  Now open blog/post/templates/detail.html and add the code below

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>{{ object.title }}</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/css/bootstrap.min.css">
    <script src="https://code.jquery.com/jquery-3.1.1.slim.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tether/1.4.0/js/tether.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/js/bootstrap.min.js"></script>
</head>
<body>
<div class="container">
    <h3 class="text-primary py-2">Quick Blog</h3>
</div>
<nav class="navbar navbar-toggleable-md bg-inverse">
    <div class="container">
        <a class="navbar-brand text-white" href="/">Home</a>
    </div>
</nav>
<div class="container">
    <div class="card">
        <img class="card-img-top" src="{{ object.image.url }}" alt="{{ object.title }}" height="300">
        <div class="card-block">
            <div class="card-title">
                <h3 class="mt-0"><a href="{% url 'post_detail' object.id %}">{{ object.title }}</a></h3>
            </div>
            <p>By <strong>{{ object.author }} </strong> on <strong>{{ object.category }}</strong>
                Posted at: <strong>{{ object.created_at|timesince }} ago</strong>
            </p>
            <p>{{ object.body }}</p>
        </div>
    </div>
</div>
<div id="footer" class="bg-inverse text-white text-center py-2">
    Copyright @ Quick Blog {% now 'Y' %}
</div>
</body>
</html>
```

#### 20 URLS
##### Now Let us add urls for homepage and post detail page
  open blog/blog/urls.py and add following code

```
from django.conf.urls import url
from django.conf.urls.static import static
from django.contrib import admin
from django.urls import path
from post.views import LandingPage
from post.views import PostDetail

from . import settings

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^$', LandingPage.as_view()),
    path('posts/<int:pk>/', PostDetail.as_view(), name='post_detail'),
]

urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)

```

 
#### 21 Go to http://localhost:8000/ 
###### You could see some thing like this. All The Post List

![Imgur](https://i.imgur.com/i3OISn0.png)

***

#### 22 Click on one of the post , you will be redirect to its detail page.
##### You could see something like below

![Imgur](https://i.imgur.com/i3OISn0.png)