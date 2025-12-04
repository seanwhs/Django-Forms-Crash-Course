# **📘 Django Forms Learner Guide**

---

# **1. What You Will Learn**

By the end of this module, you will be able to:

✅ Create Django Forms and ModelForms
✅ Validate user input
✅ Use forms inside views (function-based & class-based)
✅ Build formsets (multiple forms at once)
✅ Upload files with forms
✅ Follow best practices for security

---

# **2. What Are Django Forms?**

Forms are how users send data to your application. Django helps you by:

* Rendering input fields
* Validating user data
* Displaying errors
* Saving valid data to the database

A Django form looks like this:

```python
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=50)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

**Key parts:**

* Fields → define what data to collect
* Widgets → control how fields look
* Validation → ensures clean and safe data

---

# **3. Django Form Types**

### **A. `forms.Form`**

Used when you want full control.
Good for: Contact forms, search forms, signup pages.

### **B. `forms.ModelForm`**

Automatically generates fields from a model.
Good for: Creating/editing database objects.

Example:

```python
class BlogPostForm(forms.ModelForm):
    class Meta:
        model = BlogPost
        fields = ["title", "content"]
```

---

# **4. Field Types & Widgets**

### **Common Field Types**

* `CharField` – short text
* `EmailField` – must be a valid email
* `IntegerField` – numbers only
* `ChoiceField` – dropdowns
* `BooleanField` – checkboxes
* `FileField` / `ImageField` – uploads

### **Widgets**

Control the *appearance* of fields.

```python
forms.CharField(widget=forms.TextInput(attrs={"placeholder": "Your Name"}))
```

---

# **5. Form Validation**

Django validates forms for you. You can also add your own logic.

### **Field-level validation**

```python
def clean_username(self):
    value = self.cleaned_data["username"]
    if " " in value:
        raise forms.ValidationError("No spaces allowed")
    return value
```

### **Form-level validation**

Used when multiple fields must be compared.

```python
def clean(self):
    cleaned = super().clean()
    if cleaned.get("password") != cleaned.get("confirm_password"):
        raise forms.ValidationError("Passwords must match")
```

---

# **6. Using Forms in Views**

### **Function-Based View (FBV)**

```python
def signup(request):
    form = SignupForm(request.POST or None)
    if form.is_valid():
        # process data
        return redirect("success")
    return render(request, "signup.html", {"form": form})
```

### **Class-Based Views (CBVs)**

```python
class SignUpView(FormView):
    template_name = "signup.html"
    form_class = SignupForm
    success_url = "/thanks/"
```

---

# **7. ModelForms & Saving Data**

ModelForms make database interactions easy.

```python
def create_post(request):
    form = BlogPostForm(request.POST or None)
    if form.is_valid():
        form.save()
        return redirect("post_list")
```

### **Editing Existing Objects**

```python
form = BlogPostForm(request.POST or None, instance=post)
```

---

# **8. Formsets & Multiple Forms**

Formsets let you display many forms at once (e.g., multiple images).

Example:

```python
from django.forms import formset_factory

ImageFormSet = formset_factory(ImageForm, extra=3)
```

---

# **9. Uploading Files**

To upload files, you need:

### In template:

```html
<form method="POST" enctype="multipart/form-data">
```

### In view:

```python
form = PhotoForm(request.POST, request.FILES)
```

### Example form:

```python
class PhotoForm(forms.ModelForm):
    class Meta:
        model = Photo
        fields = ["image", "caption"]
```

---

# **10. Security Checklist**

Always ensure:

✔ CSRF token is included in every POST form
✔ Use `form.cleaned_data` instead of `request.POST`
✔ Server-side validation is always present
✔ Never trust client-side validation alone
✔ Avoid exposing sensitive fields

---

# **11. Common Errors & Fixes**

| Error                       | Cause                    | Fix                               |
| --------------------------- | ------------------------ | --------------------------------- |
| *“This field is required.”* | Missing POST value       | Check `name=` in HTML input       |
| *Images not saving*         | Missing `enctype`        | Add `multipart/form-data`         |
| *Form not saving model*     | Using `forms.Form`       | Use `ModelForm`                   |
| *Form not showing errors*   | Missing form error block | Add `{{ form.non_field_errors }}` |

---

# **12. Practice Tasks (Highly Recommended)**

### ✔ Beginner Tasks

* Build a contact form
* Add custom widgets
* Create a signup form with password validation

### ✔ Intermediate Tasks

* Build a BlogPost model + ModelForm
* Add image upload
* Convert FBV to CBV

### ✔ Advanced Tasks

* Build an inline formset for subtasks
* Make dynamic dropdowns using AJAX or HTMX
* Create a multi-step form wizard

---

# **13. Mini Project (End-of-Module)**

## **Task Manager App**

* `TaskForm` for creating tasks
* Inline formset for subtasks
* File attachments (optional)
* Create/Edit/Delete task pages
* Use CBVs for cleaner structure

Expected Outcome:
✔ A complete working CRUD flow using Django forms.

---

# **14. Quick Reference (Cheat Sheet)**

### Create a form:

```python
class MyForm(forms.Form):
    field = forms.CharField()
```

### Create a ModelForm:

```python
class MyForm(forms.ModelForm):
    class Meta:
        model = MyModel
        fields = "__all__"
```

### Use in a view:

```python
form = MyForm(request.POST)
if form.is_valid():
    ...
```

### Render in template:

```html
<form method="POST">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Submit</button>
</form>
```
