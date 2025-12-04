# **📋 Django Forms Pre-Course Quiz**

**Instructions:** Choose the correct answer or fill in the blank.

---

## **Section 1 — Python & Django Basics**

1. What is the purpose of `__init__` in a Python class?
2. Which of the following is a valid Python data type for storing text?
   a) int
   b) str
   c) bool
   d) float
3. What does `pip install django` do?
4. True or False: Django is a front-end framework.
5. Which command creates a new Django project?
   a) `django-create project mysite`
   b) `django-admin startproject mysite`
   c) `python startproject mysite`
   d) `django newproject mysite`

---

## **Section 2 — Web Forms & HTTP**

6. Which HTTP method is typically used to submit form data?
7. True or False: GET requests should be used to submit sensitive data like passwords.
8. What is the main purpose of an HTML form?
9. Fill in the blank: The `<input>` tag in HTML defines a _______ in a form.
10. Which HTTP status code generally indicates a successful form submission and redirection?

---

## **Section 3 — Django Forms Awareness**

11. Name two types of forms provided by Django.
12. True or False: `forms.ModelForm` requires manual definition of all fields.
13. What is the difference between a field and a widget in Django forms?
14. Fill in the blank: In Django, server-side form validation is typically performed using the `______` method.
15. Which Django template tag is required for CSRF protection in POST forms?

---

# **Answer Key — Pre-Course Quiz**

### **Section 1 — Python & Django Basics**

1. It initializes a new instance of the class (constructor).
2. **b) str**
3. Installs the Django framework/library in your Python environment.
4. **False** — Django is a back-end web framework.
5. **b) `django-admin startproject mysite`**

### **Section 2 — Web Forms & HTTP**

6. **POST** (though GET is used for fetching data).
7. **False** — sensitive data should always use POST.
8. To collect user input and send it to a server.
9. **Field** (or input element).
10. **302** (redirect) or **200** (success depending on implementation).

### **Section 3 — Django Forms Awareness**

11. **`forms.Form`** and **`forms.ModelForm`**
12. **False** — `ModelForm` generates fields automatically from a model.
13. **Field** defines the type of data (e.g., CharField); **widget** controls how it is rendered in HTML (e.g., TextInput).
14. **`clean()`** (or `clean_<field>()` for field-level validation).
15. **`{% csrf_token %}`**

---

✅ **Purpose:**
This pre-course quiz helps trainers assess learners’ knowledge in:

* Python & Django fundamentals
* HTTP methods and HTML forms
* Django forms concepts (Form vs ModelForm, validation, CSRF)

