# 🎤 **Django Forms Crash Course — Slide Deck**

---

## **Slide 1 — Title**

# **Django Forms Crash Course**

Build clean, secure, and powerful input forms in Django
**Beginner → Intermediate**

---

## **Slide 2 — Agenda**

* What are Django Forms?
* Form vs ModelForm
* Validation
* Forms in Views (FBV & CBV)
* Formsets & File Uploads
* Security Best Practices
* Mini Project

---

## **Slide 3 — What Are Forms?**

Forms allow users to send data to your app:

* Create accounts
* Submit contact messages
* Upload files
* Edit data

Django handles:
✔ Rendering
✔ Validation
✔ Error messages
✔ Security

---

## **Slide 4 — Django Form Types**

### **1. `forms.Form`**

* Full control
* Good for custom forms (contact, login)

### **2. `forms.ModelForm`**

* Auto-generates fields from a model
* Best for CRUD operations

---

## **Slide 5 — Example: Simple Form**

```python
class ContactForm(forms.Form):
    name = forms.CharField(max_length=50)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

---

## **Slide 6 — Fields & Widgets**

### **Field Types**

* CharField
* EmailField
* IntegerField
* ChoiceField
* BooleanField
* FileField / ImageField

### **Widgets**

Control field appearance
`TextInput`, `Textarea`, `PasswordInput`, `Select`

---

## **Slide 7 — Validation Basics**

Django validates automatically.
You can add custom checks using:

### Field-level

```python
def clean_username(self):
    ...
```

### Form-level

```python
def clean(self):
    ...
```

---

## **Slide 8 — Example: Custom Validation**

```python
def clean(self):
    cleaned = super().clean()
    if cleaned["password"] != cleaned["confirm_password"]:
        raise forms.ValidationError("Passwords must match")
```

---

## **Slide 9 — Using Forms in Views (FBV)**

```python
def signup(request):
    form = SignupForm(request.POST or None)
    if form.is_valid():
        ...
        return redirect("success")
    return render(request, "signup.html", {"form": form})
```

---

## **Slide 10 — Using Forms in Views (CBV)**

```python
class SignUpView(FormView):
    form_class = SignupForm
    template_name = "signup.html"
    success_url = "/thanks/"
```

Cleaner, reusable, structured.

---

## **Slide 11 — ModelForms**

```python
class BlogPostForm(forms.ModelForm):
    class Meta:
        model = BlogPost
        fields = ["title", "content"]
```

Benefits:
✔ Easy CRUD
✔ Automatically saves to DB
✔ Auto-validates based on model fields

---

## **Slide 12 — Saving ModelForms**

```python
def create_post(request):
    form = BlogPostForm(request.POST)
    if form.is_valid():
        form.save()
```

### Editing Existing Data

```python
form = BlogPostForm(instance=post)
```

---

## **Slide 13 — Formsets**

Use when you want **multiple forms on one page**.

Examples:

* Multiple images
* Subtasks
* Line items in an invoice

```python
ImageFormSet = formset_factory(ImageForm, extra=3)
```

---

## **Slide 14 — Inline Formsets**

Attach multiple child objects to a parent.

Example: BlogPost + Multiple Images

```python
inline_formset_factory(BlogPost, Image, ...)
```

---

## **Slide 15 — File Uploads**

### Requirements:

1. Template must include:

```html
<form enctype="multipart/form-data">
```

2. View must include:

```python
form = PhotoForm(request.POST, request.FILES)
```

3. Model needs:

```python
image = models.ImageField(upload_to="photos/")
```

---

## **Slide 16 — Security Essentials**

* Always use `{{ csrf_token }}`
* Validate user data (server-side)
* Escape output (`{{ variable }}`)
* Never trust JavaScript-only validation
* Avoid exposing sensitive fields

---

## **Slide 17 — Common Errors**

**“This field is required”** → Missing POST name
**Image won’t upload** → Missing `enctype`
**Form not saving** → Using `Form` instead of `ModelForm`
**Errors not showing** → Missing error blocks

---

## **Slide 18 — Mini Project**

### **Task Manager App**

* TaskForm (ModelForm)
* Inline formset for subtasks
* Create/Edit/Delete
* File upload for attachments
* Success message on submit

Goal: full CRUD workflow with validation & security.

---

## **Slide 19 — Quick Reference**

* `forms.Form` → custom forms
* `forms.ModelForm` → auto-DB forms
* `.is_valid()` → validates
* `form.save()` → saves model
* Formsets → multiple forms
* `request.FILES` → uploads

---

## **Slide 20 — Thank You!**

Questions?
Want more modules?

* Django Models
* Django Authentication
* Django REST Framework
* HTMX + Django

