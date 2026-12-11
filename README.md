# EX01 Developing a Simple Webserver

# Date:
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
from django.http import HttpResponse

def home(request):
    return HttpResponse("""
    <h1>Hello Everyone!</h1>

    <h2>Name:M.LITHISH ADITHYA</h2>

    <h2>Register Number:26012978</h2>

    <h2>TCP/IP Protocol Suite</h2>

    <h3>Application Layer</h3>
    <p>HTTP, HTTPS, FTP, SMTP, DNS, SSH</p>

    <h3>Transport Layer</h3>
    <p>TCP, UDP</p>

    <h3>Internet Layer</h3>
    <p>IP, ICMP, IGMP, ARP</p>

    <h3>Network Access Layer</h3>
    <p>Ethernet, Wi-Fi</p>
    """)
admin.py

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('app.urls')),
]
settings.py

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'app',
]
app.py

from django.contrib import admin
from .models import web

admin.site.register(web)


from django.db import models

class web(models.Model):
    name = models.CharField(max_length=100)
    description = models.CharField(max_length=200)

    def __str__(self):
        return self.name



# OUTPUT:
<img width="1917" height="987" alt="Screenshot 2026-11-21 090616" src="https://github.com/user-attachments/assets/fa475400-df15-4c16-bac2-0d8935a0691e" />

# RESULT:
The program for implementing simple webserver is executed successfully.
