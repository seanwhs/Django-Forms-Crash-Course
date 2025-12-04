# **Django Forms Crash Course — Full Lesson Plan**

---

# **🕘 Total Duration: 6 Hours**

---

# **📍 Lesson Objectives**

By the end of the course, students will be able to:

* Create and use Django `Form` and `ModelForm` classes
* Implement validation using built-in and custom methods
* Handle form submissions in function-based and class-based views
* Build multi-form workflows using Formsets
* Upload files using Django forms
* Implement secure and scalable form patterns
* Build a small project using forms end-to-end

---

# **🧭 Lesson Outline**

---

## **🔹 1. Introduction to Django Forms (60 minutes)**

### **Learning Goals**

* Understand what Django forms do
* Know the difference between `Form` and `ModelForm`

### **Topics**

* Purpose of forms in web apps
* Form anatomy (fields, widgets, labels)
* Rendering forms (auto vs manual)

### **Demo**

Create a simple contact form:

```python
# forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=50)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

### **Activity (Hands-on)**

Students create an "FeedbackForm" with 3 fields.

### **Assessment**

Instructor checks if form renders correctly in the template.

---

## **🔹 2. Fields, Widgets, and Validation (90 minutes)**

### **Learning Goals**

* Understand built-in fields & widgets
* Apply custom validation logic

### **Topics**

* Common field types
* Widgets and customizing attributes
* Validation workflows:

  * `clean_<field>()`
  * `clean()`
  * raising `ValidationError`

### **Demo**

Build a Signup Form with custom validation:

```python
class SignupForm(forms.Form):
    username = forms.CharField()
    password = forms.CharField(widget=forms.PasswordInput)
    confirm_password = forms.CharField(widget=forms.PasswordInput)

    def clean(self):
        cleaned = super().clean()
        if cleaned.get("password") != cleaned.get("confirm_password"):
            raise forms.ValidationError("Passwords must match")
        return cleaned
```

### **Activity**

Students enforce:

* Minimum password length
* Email must be from specific domain

### **Assessment**

Run test submissions to trigger validation errors.

---

## **🔹 3. ModelForms & Saving Data (60 minutes)**

### **Learning Goals**

* Use ModelForms to interact with the database
* Save and update model instances

### **Topics**

* Comparison to plain forms
* `Meta` class (fields, exclude, widgets)
* Using `commit=False`
* Editing existing data (`instance=`)

### **Demo**

Blog Post creation form:

```python
class BlogPostForm(forms.ModelForm):
    class Meta:
        model = BlogPost
        fields = ["title", "content", "tags"]
```

### **Activity**

Students build a "ProductForm" for a Product model.

### **Assessment**

Form saves to database successfully.

---

## **🔹 4. Form Handling in Views (60 minutes)**

### **Learning Goals**

* Correctly handle GET/POST requests
* Implement PRG (Post-Redirect-Get) pattern
* Use class-based views for forms

### **Topics**

* `request.POST`
* `form.is_valid()`
* Redirecting after success
* CBVs:

  * `FormView`
  * `CreateView`
  * `UpdateView`

### **Demo (FBV)**

```python
def create_post(request):
    form = BlogPostForm(request.POST or None)
    if form.is_valid():
        form.save()
        return redirect("post_list")
    return render(request, "create_post.html", {"form": form})
```

### **Demo (CBV)**

```python
class PostCreateView(CreateView):
    model = BlogPost
    fields = ["title", "content"]
    success_url = "/posts/"
```

### **Activity**

Students convert a FBV form submission to a CBV version.

---

## **🔹 5. Advanced Forms: Formsets, Files & Dynamic Forms (60 minutes)**

### **Learning Goals**

* Understand multi-entry formsets
* Upload images/files
* Build dynamic forms

### **Topics**

* `formset_factory`
* `modelformset_factory`
* Inline formsets
* Image upload fields
* Dynamic form field behavior

### **Demo: File Upload**

```python
class PhotoForm(forms.ModelForm):
    class Meta:
        model = Photo
        fields = ["image", "caption"]
```

View:

```python
def upload_photo(request):
    form = PhotoForm(request.POST, request.FILES)
```

### **Activity**

Students build an inline formset to attach multiple images to a blog post.

---

## **🔹 6. Security & Best Practices (30 minutes)**

### **Topics**

* CSRF
* Preventing XSS
* Safe field handling
* Avoiding over-posting
* When to use Django Rest Framework instead

### **Mini Quiz**

5 quick questions on security issues.

---

## **🔹 Final Mini-Project (45–60 minutes)**

### **Project: Task Manager With Subtasks**

Students build:

* `TaskForm` (ModelForm)
* Inline formset for subtasks
* Create + Edit views
* File upload for attachments
* Success message on submit

### **Deliverables**

* Working task creation page
* Working edit page (with formsets)
* Proper validation
* Redirect on success

### **Assessment**

Instructor checks:

* No errors on submission
* Data stored correctly
* Secure form handling
