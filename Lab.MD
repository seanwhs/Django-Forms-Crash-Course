# 📘 **DJANGO FORMS LABS — FULL LAB BOOK**

---

# **LAB OVERVIEW**

## **Lab 1 — Basic Django Forms**

* Create a Form
* Render it in a template
* Validate user input
* Display errors
* *(Optional)* Styling forms

## **Lab 2 — ModelForms & CRUD**

* Create ModelForms
* Save & update model instances
* Build a Create + Edit + List flow
* Add custom validation
* *(Optional)* Use Class-Based Views

## **Lab 3 — Inline Formsets (Parent/Child Forms)**

* Create parent + child models
* Build inline formsets
* Save multiple related rows at once
* Delete rows
* *(Optional)* Dynamic extra rows

## **Lab 4 — File & Image Uploads**

* FileField & ImageField
* `request.FILES`
* Media settings
* Display uploaded files
* *(Optional)* Multiple uploads formset

## **Lab 5 — Capstone Project: Task Manager**

* Combine all modules
* TaskForm + SubTaskFormset
* Validation
* File attachments
* List + Detail views
* *(Optional)* HTMX live dynamic forms

---

# ————————————————————————

# 🧪 **LAB 1 — BASIC DJANGO FORMS**

**Duration:** 45–60 minutes
**Difficulty:** Beginner

---

## **Objectives**

Students will:

* ✔ Create Django Forms
* ✔ Render forms in templates
* ✔ Submit data with POST
* ✔ Display validation & error messages

---

## **1. Setup**

Create a new project:

```bash
django-admin startproject forms_demo
cd forms_demo
python manage.py startapp core
```

Add `"core"` to `INSTALLED_APPS`.

---

## **2. Create the Form**

`core/forms.py`:

```python
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=50)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

---

## **3. Build the View**

`core/views.py`:

```python
from django.shortcuts import render
from .forms import ContactForm

def contact(request):
    form = ContactForm(request.POST or None)

    if form.is_valid():
        cleaned = form.cleaned_data
        return render(request, "core/success.html", {"data": cleaned})

    return render(request, "core/contact.html", {"form": form})
```

---

## **4. Template**

`core/templates/core/contact.html`:

```html
<h2>Contact Us</h2>

<form method="POST">
    {% csrf_token %}
    {{ form.non_field_errors }}
    {{ form.as_p }}

    <button type="submit">Submit</button>
</form>
```

---

## **5. Verify**

* ✔ Form displays correctly
* ✔ Errors appear when fields are empty
* ✔ Success page receives user input

---

## **6. Troubleshooting**

| Issue            | Fix                          |
| ---------------- | ---------------------------- |
| No CSRF token    | Add `{% csrf_token %}`       |
| Fields missing   | Check `<form method="POST">` |
| Errors invisible | Add `{{ form.errors }}`      |

---

## **7. Lab Extension**

* Add placeholders
* Add custom CSS
* Add additional fields
* Add field-level validation

---

# ————————————————————————

# 🧪 **LAB 2 — MODELFORMS & CRUD**

**Duration:** 60–90 minutes
**Difficulty:** Intermediate

---

## **Objectives**

* ✔ Build CRUD views using ModelForms
* ✔ Save & update model instances
* ✔ Use form validation
* ✔ Build lists & detail pages

---

## **1. Create Models**

`core/models.py`:

```python
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=6, decimal_places=2)
    description = models.TextField(blank=True)

    def __str__(self):
        return self.name
```

Run migrations.

---

## **2. ModelForm**

`core/forms.py`:

```python
class ProductForm(forms.ModelForm):
    class Meta:
        model = Product
        fields = ["name", "price", "description"]
```

---

## **3. Create View**

```python
def create_product(request):
    form = ProductForm(request.POST or None)

    if form.is_valid():
        form.save()
        return redirect("product_list")

    return render(request, "core/product_form.html", {"form": form})
```

---

## **4. Edit View**

```python
def edit_product(request, pk):
    product = Product.objects.get(id=pk)
    form = ProductForm(request.POST or None, instance=product)

    if form.is_valid():
        form.save()
        return redirect("product_list")

    return render(request, "core/product_form.html", {"form": form})
```

---

## **5. Product List**

```python
def product_list(request):
    products = Product.objects.all()
    return render(request, "core/product_list.html", {"products": products})
```

---

## **6. Validation Exercise**

Add to `ProductForm`:

```python
def clean_price(self):
    price = self.cleaned_data["price"]
    if price <= 0:
        raise forms.ValidationError("Price must be positive.")
    return price
```

---

## **7. Verification**

* ✔ Create product
* ✔ Edit product
* ✔ Validation error appears

---

## **8. Challenges**

* Add delete view
* Add pagination
* Add search form
* Convert FBV to CBV

---

# ————————————————————————

# 🧪 **LAB 3 — INLINE FORMSETS (Parent + Child)**

**Duration:** 60–90 minutes
**Difficulty:** Advanced

---

## **Objectives**

* ✔ Use inline formsets
* ✔ Save parent + children in a single submit
* ✔ Use management forms
* ✔ Allow deletion of child rows

---

## **1. Models**

```python
class Invoice(models.Model):
    title = models.CharField(max_length=200)
    date = models.DateField()


class LineItem(models.Model):
    invoice = models.ForeignKey(Invoice, on_delete=models.CASCADE, related_name="items")
    name = models.CharField(max_length=200)
    qty = models.IntegerField()
    price = models.DecimalField(max_digits=6, decimal_places=2)
```

---

## **2. Formset**

```python
from django.forms import inlineformset_factory
from .models import Invoice, LineItem

LineItemFormSet = inlineformset_factory(
    Invoice, LineItem,
    fields=("name", "qty", "price"),
    extra=2,
    can_delete=True
)
```

---

## **3. View**

```python
def create_invoice(request):
    invoice_form = InvoiceForm(request.POST or None)
    formset = LineItemFormSet(request.POST or None)

    if invoice_form.is_valid() and formset.is_valid():
        invoice = invoice_form.save()
        formset.instance = invoice
        formset.save()
        return redirect("invoice_list")

    return render(request, "core/invoice_form.html", {
        "invoice_form": invoice_form,
        "formset": formset
    })
```

---

## **4. Template**

```html
{{ formset.management_form }}

{% for form in formset %}
    <div>
        {{ form.as_p }}
    </div>
{% endfor %}
```

---

## **5. Verification**

* ✔ Formset appears
* ✔ Multiple line items save
* ✔ Deletion works

---

## **6. Challenges**

* Add total price auto-calculation
* Add JavaScript dynamic rows
* Add an edit view

---

# ————————————————————————

# 🧪 **LAB 4 — FILE & IMAGE UPLOADS**

**Duration:** 45–60 minutes
**Difficulty:** Intermediate

---

## **Objectives**

* ✔ Use FileField & ImageField
* ✔ Handle `request.FILES`
* ✔ Configure MEDIA_URL & MEDIA_ROOT
* ✔ Display uploaded images

---

## **1. Settings**

Add to `settings.py`:

```python
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

Update `urls.py`:

```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

---

## **2. Model**

```python
class Photo(models.Model):
    image = models.ImageField(upload_to="photos/")
    caption = models.CharField(max_length=200)
```

---

## **3. Form**

```python
class PhotoForm(forms.ModelForm):
    class Meta:
        model = Photo
        fields = ["image", "caption"]
```

---

## **4. View**

```python
def upload_photo(request):
    form = PhotoForm(request.POST or None, request.FILES or None)

    if form.is_valid():
        form.save()
        return redirect("photo_list")

    return render(request, "core/photo_form.html", {"form": form})
```

---

## **5. Template**

```html
<form method="POST" enctype="multipart/form-data">
    {% csrf_token %}
    {{ form.as_p }}
    <button>Upload</button>
</form>
```

---

## **6. Verification**

* ✔ Image uploads
* ✔ File appears in `/media/photos/...`
* ✔ Image displays correctly

---

## **7. Challenges**

* Multiple uploads (formset)
* Thumbnail previews
* Drag-and-drop uploader

---

# ————————————————————————

# 🧪 **LAB 5 — CAPSTONE PROJECT: TASK MANAGER**

**Duration:** 1.5–3 hours
**Difficulty:** Intermediate → Advanced

> This capstone lab combines *all previous labs* into one project.

---

## **Objectives**

* ✔ Create Task model with attachment
* ✔ Add SubTask inline formset
* ✔ Implement validation
* ✔ Save parent + children
* ✔ Display tasks & subtasks
* ✔ *(Optional)* Add HTMX dynamic forms

---

## **1. Models**

```python
class Task(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField()
    due_date = models.DateField(blank=True, null=True)
    attachment = models.FileField(upload_to="attachments/", blank=True, null=True)


class SubTask(models.Model):
    task = models.ForeignKey(Task, on_delete=models.CASCADE, related_name="subtasks")
    name = models.CharField(max_length=200)
    is_done = models.BooleanField(default=False)
```

---

## **2. Forms**

```python
class TaskForm(forms.ModelForm):
    class Meta:
        model = Task
        fields = ["title", "description", "due_date", "attachment"]
```

Formset:

```python
SubTaskFormSet = inlineformset_factory(
    Task, SubTask,
    fields=("name", "is_done"),
    extra=2,
    can_delete=True
)
```

---

## **3. View**

```python
def create_task(request):
    task_form = TaskForm(request.POST or None, request.FILES or None)
    formset = SubTaskFormSet(request.POST or None)

    if task_form.is_valid() and formset.is_valid():
        task = task_form.save()
        formset.instance = task
        formset.save()
        return redirect("task_list")

    return render(request, "task_form.html", {
        "task_form": task_form,
        "formset": formset
    })
```

---

## **4. Template**

```html
<form method="POST" enctype="multipart/form-data">
    {% csrf_token %}

    <h3>Task Details</h3>
    {{ task_form.as_p }}

    <h3>Subtasks</h3>
    {{ formset.management_form }}
    {% for form in formset %}
        <div class="subtask">
            {{ form.as_p }}
        </div>
    {% endfor %}

    <button>Save Task</button>
</form>
```

---

## **5. Display Page**

```html
<ul>
{% for task in tasks %}
    <li>
        {{ task.title }}
        {% if task.attachment %}
            <a href="{{ task.attachment.url }}">Download</a>
        {% endif %}
        <ul>
            {% for s in task.subtasks.all %}
                <li>{{ s.name }} — {{ s.is_done|yesno:"Done,Pending" }}</li>
            {% endfor %}
        </ul>
    </li>
{% endfor %}
</ul>
```

---

## **6. Verification Checklist**

* ✔ Task saves
* ✔ Subtasks save
* ✔ File upload works
* ✔ Subtasks can be deleted
* ✔ Formset errors display properly

---

## **7. Optional Advanced Challenges**

* Add login protection
* Add task status & priority
* Add HTMX dynamic subtasks
* Add pagination
* Add categories & filtering

