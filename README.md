# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAMsettings.configure( DEBUG=True, SECRET_KEY='abc123', ROOT_URLCONF=name, ALLOWED_HOSTS=['*'], DATABASES={'default': {'ENGINE': 'django.db.backends.sqlite3', 'NAME': 'students.db'}}, INSTALLED_APPS=['django.contrib.contenttypes'], MIDDLEWARE=['django.middleware.csrf.CsrfViewMiddleware'], TEMPLATES=[{'BACKEND': 'django.template.backends.django.DjangoTemplates'}], )

import django django.setup()

from django.db import models, connection from django.shortcuts import redirect from django.http import HttpResponse from django.urls import path from django.template import engines

---------- DATABASE TABLE ----------
class Student(models.Model): name = models.CharField(max_length=100) register_no = models.CharField(max_length=20) department = models.CharField(max_length=50)

class Meta:
    app_label = 'students'
if Student._meta.db_table not in connection.introspection.table_names(): with connection.schema_editor() as editor: editor.create_model(Student)

---------- HTML PAGES ----------
LIST_PAGE = """

Student Records
Add Student
{% csrf_token %} Name: Register No: Department: Add
All Students
{% for s in students %} {% endfor %}
Name	Register No	Department	Action
{{ s.name }}	{{ s.register_no }}	{{ s.department }}	Edit Delete
"""
EDIT_PAGE = """

Edit Student
{% csrf_token %} Name:

Register No:

Department:

Update Cancel """
def show(request, html, data): page = engines['django'].from_string(html) return HttpResponse(page.render(data, request))

---------- CRUD FUNCTIONS ----------
def home(request): # READ return show(request, LIST_PAGE, {'students': Student.objects.all()})

def add(request): # CREATE if request.method == 'POST': Student.objects.create(name=request.POST['name'], register_no=request.POST['register_no'], department=request.POST['department']) return redirect('/')

def edit(request, id): # UPDATE student = Student.objects.get(id=id) if request.method == 'POST': student.name = request.POST['name'] student.register_no = request.POST['register_no'] student.department = request.POST['department'] student.save() return redirect('/') return show(request, EDIT_PAGE, {'student': student})

def delete(request, id): # DELETE Student.objects.get(id=id).delete() return redirect('/')

---------- URLS ----------
urlpatterns = [ path('', home), path('add/', add), path('edit/int:id/', edit), path('delete/int:id/', delete), ]

---------- START THE SERVER ----------
if name == 'main': from django.core.management import execute_from_command_line execute_from_command_line([sys.argv[0], 'runserver']) ~~~



## OUTPUT
<img width="1896" height="966" alt="image" src="https://github.com/user-attachments/assets/fd98e2a4-da5f-49d4-9798-c33cb7c431a6" />
<img width="1912" height="992" alt="image" src="https://github.com/user-attachments/assets/2db44ade-0074-4d69-804b-f34b34834eee" />
<img width="1906" height="907" alt="image" src="https://github.com/user-attachments/assets/1a156a8e-08d2-4e61-86f6-39bb0f726051" />
<img width="1917" height="911" alt="image" src="https://github.com/user-attachments/assets/d39b804d-1d5f-422a-8a07-3612fc96dd75" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


