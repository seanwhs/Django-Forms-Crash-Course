# **📄 Django Forms Cheat Sheet**

## **1. Creating a Basic Form**

```python
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=50)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

* `forms.CharField` → text input
* `forms.EmailField` → validated email
* `widget=forms.Textarea` → multi-line input

---

## **2. Creating a ModelForm**

```python
from django.forms import ModelForm
from .models import BlogPost

class BlogPostForm(ModelForm):
    class Meta:
        model = BlogPost
        fields = ['title', 'content']
```

* Automatically generates fields from model
* Use `commit=False` to modify before saving

---

## **3. Field Types**

| Field Type           | Usage              |
| -------------------- | ------------------ |
| CharField            | Short text         |
| EmailField           | Email addresses    |
| IntegerField         | Numbers            |
| ChoiceField          | Dropdown selection |
| BooleanField         | Checkbox           |
| FileField/ImageField | File uploads       |

---

## **4. Widgets**

* Customize HTML rendering of a field:

```python
forms.CharField(widget=forms.TextInput(attrs={'placeholder': 'Your name'}))
```

* Common widgets: `TextInput`, `Textarea`, `PasswordInput`, `CheckboxInput`, `Select`

---

## **5. Validation**

### Field-level:

```python
def clean_username(self):
    value = self.cleaned_data['username']
    if ' ' in value:
        raise forms.ValidationError("No spaces allowed")
    return value
```

### Form-level:

```python
def clean(self):
    cleaned = super().clean()
    if cleaned.get('password') != cleaned.get('confirm_password'):
        raise forms.ValidationError("Passwords must match")
```

---

## **6. Using Forms in Views**

### Function-Based View (FBV)

```python
def signup(request):
    form = SignupForm(request.POST or None)
    if form.is_valid():
        form.save()
        return redirect('success')
    return render(request, 'signup.html', {'form': form})
```

### Class-Based View (CBV)

```python
from django.views.generic.edit import FormView

class SignUpView(FormView):
    template_name = 'signup.html'
    form_class = SignupForm
    success_url = '/thanks/'
```

---

## **7. Formsets & Inline Formsets**

```python
from django.forms import formset_factory, inlineformset_factory

# Regular formset
ImageFormSet = formset_factory(ImageForm, extra=3)

# Inline formset (parent-child)
LineItemFormSet = inlineformset_factory(Invoice, LineItem, fields=('name','qty','price'), extra=2)
```

---

## **8. File Uploads**

* Template:

```html
<form method="POST" enctype="multipart/form-data">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Upload</button>
</form>
```

* View:

```python
form = PhotoForm(request.POST or None, request.FILES or None)
if form.is_valid():
    form.save()
```

---

## **9. Security Best Practices**

* Include `{% csrf_token %}` in all POST forms
* Always validate on the server side (`clean()` / `clean_<field>()`)
* Never trust client-side validation only
* Use `form.cleaned_data` instead of `request.POST` directly

---

## **10. Common Patterns**

* **Redirect after POST (PRG pattern)**:

```python
if form.is_valid():
    form.save()
    return redirect('success')
```

* **Editing existing objects**:

```python
form = BlogPostForm(request.POST or None, instance=post)
```

