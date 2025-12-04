# **✅ Django Forms Full Course Quiz + Answer Key**

---

## **Session 1 — Basics of Django Forms**

**Quiz Questions**

1. What is the difference between `forms.Form` and `forms.ModelForm`?
2. List three benefits of using Django forms over plain HTML forms.
3. Which method renders a form as paragraph tags in a template?
4. True or False: Django automatically provides server-side validation for all forms.

**Answer Key**

1. `forms.Form` is manually defined, not tied to a model. `forms.ModelForm` automatically generates fields from a Django model.
2. Automatic validation, error handling, easy form rendering, integration with models (ModelForm), CSRF protection.
3. `{{ form.as_p }}`
4. True

---

## **Session 2 — Fields & Validation**

**Quiz Questions**

1. Name three common Django form fields.
2. Difference between `clean_<field>()` and `clean()` methods?
3. How do you disallow spaces in a username field?
4. How do you add a placeholder to a field?
5. True or False: Client-side validation is sufficient.

**Answer Key**

1. `CharField`, `EmailField`, `IntegerField`, `ChoiceField`, `BooleanField`, `FileField`/`ImageField`
2. `clean_<field>()` validates a single field; `clean()` validates multiple fields together.
3. Use `clean_username(self)` method in the form and raise `ValidationError` if spaces exist.
4. `forms.CharField(widget=forms.TextInput(attrs={'placeholder': 'Your Name'}))`
5. False — always validate server-side

---

## **Session 3 — ModelForms & Saving Data**

**Quiz Questions**

1. What is the purpose of the `Meta` class in a ModelForm?
2. Explain `commit=False` in saving a ModelForm.
3. How do you pre-fill a form with data from an existing instance?
4. Name one advantage of ModelForms over manual forms.

**Answer Key**

1. Specifies the model and fields to include in the form.
2. Creates a model instance without saving to the database immediately, allowing modification before saving.
3. Pass `instance=model_instance` when creating the form: `form = BlogPostForm(instance=post)`
4. Reduces boilerplate code for CRUD operations; automatic validation for model fields.

---

## **Session 4 — Form Handling in Views**

**Quiz Questions**

1. How do you distinguish GET vs POST in a FBV?
2. Explain the PRG (Post-Redirect-Get) pattern.
3. Name two CBVs for form handling.
4. How do you redisplay a form with errors?

**Answer Key**

1. Use `if request.method == "POST": ... else: ...`
2. PRG: After POST, redirect to a GET page to prevent duplicate submissions on refresh.
3. `FormView`, `CreateView`, `UpdateView`
4. Pass the form instance to the template; Django automatically shows errors in `{{ form.errors }}`

---

## **Session 5 — Advanced Topics**

**Quiz Questions**

1. What is a formset?
2. Difference between formset and inline formset?
3. How to handle file uploads in Django forms?
4. Give an example of when dynamic fields are needed.

**Answer Key**

1. A collection of multiple forms displayed/processed together.
2. Inline formsets are tied to a parent model; standard formsets are independent forms.
3. Use `enctype="multipart/form-data"` in the template and `request.FILES` in the view.
4. Conditional fields depending on previous selections (e.g., showing “state” after selecting a country).

---

## **Session 6 — Security & Best Practices**

**Quiz Questions**

1. Why is the CSRF token important?
2. List three ways to prevent XSS in forms.
3. Should you rely solely on client-side validation?
4. True or False: Using `form.cleaned_data` is safer than `request.POST`.

**Answer Key**

1. Protects against Cross-Site Request Forgery attacks.
2. Escape output, validate input server-side, use `{{ form.as_p }}` safely, avoid injecting HTML from users.
3. No — always validate server-side.
4. True

---

# **Lab Quizzes + Answer Key**

---

### **Lab 1 — Basic Forms**

1. How do you render form errors? → `{{ form.errors }}` or `{{ form.non_field_errors }}`
2. Purpose of `{% csrf_token %}` → Adds CSRF protection for POST forms
3. True or False: `request.POST` validates automatically → False

---

### **Lab 2 — ModelForms & CRUD**

1. Add validation → define `clean_<field>()` or `clean()` method in the ModelForm
2. Update existing object → pass `instance=model_instance` to form
3. Using `fields="__all__"` → all model fields are included in the form

---

### **Lab 3 — Inline Formsets**

1. Purpose of management forms → track total forms, initial forms, and deletion in formsets
2. Link formset to parent → set `formset.instance = parent_model_instance`
3. Allow deletion → use `can_delete=True` in `inlineformset_factory`

---

### **Lab 4 — File & Image Uploads**

1. Form field for image → `ImageField`
2. Required `<form>` attribute → `enctype="multipart/form-data"`
3. Access uploaded file → `request.FILES['field_name']`

---

### **Lab 5 — Capstone Task Manager**

1. Combine parent + inline formset → validate both forms, save parent, then set `formset.instance = parent` and save formset
2. Ensure file uploads save → include `request.FILES` in form initialization
3. Display subtasks → `for s in task.subtasks.all` in template
4. Optional advanced features → HTMX dynamic forms, login protection, pagination, categories/filtering

