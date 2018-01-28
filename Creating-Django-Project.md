# Create django app call post.

  `django-admin startapp post`

# Now register post to INSTALLED_APPS in settings.py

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


# Now Lets make Model for **Post** and **Post Category**
*    open blog/post/models.py and add the following code.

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

# Lets create database table by doing migrations and migrate
```
python manage.py makemigrations
```
```
python manage.py migrate
```

# Let create one superuser user to post the post
    python manage.py createsuperuser


# open blog/post/admin.py and registers Post and Category Model

```
from django.contrib import admin

# Register your models here.
from .models import Post, Category

admin.site.register(Category)
admin.site.register(Post)
```

# Let login to django admin panel http://localhost:8000/admin/


# You can see nice admin panel


# Lets open Users Section , You can see user you have created

# Lets open Category and add Some category

# Lets open Post Model and add some post


# Now We need a list of all posts in our homepage and when we click on post we need to show detail of that post.

# Open blog/post/views.py and add the following code

```
# Create your views here.
from django.views.generic import ListView, DetailView

from post.models import Post


class LandingPage(ListView):
    template_name = 'post/landing.html'
    model = Post


class PostDetail(DetailView):
    template_name = 'post/detail.html'
    model = Post

```
We have created django views for Post List and Post Detail. It is Simple isn't it.

ListView - Given by Django Which will give all list for given model here Post

DetailView - Given By Django Which will give detail page of post id

# Lets create landing.html and detail.html in blog/post/templates/post/
     blog/post/templates/post/langing.html

     blog/post/templates/post/detail.html


