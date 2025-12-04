# **📋 Django Forms Post-Course Assessment**

**Instructions:** Choose the correct answer, fill in the blank, or write a short explanation.

---

## **Section 1 — Python & Django Fundamentals**

1. Explain the purpose of `__str__()` in a Django model.
2. Which of the following is NOT a valid Django field type?
   a) CharField
   b) IntegerField
   c) ListField
   d) DateField
3. What does the `manage.py runserver` command do?
4. True or False: Django follows the MVC pattern.
5. Which of these commands creates a new Django app?
   a) `django-admin startapp myapp`
   b) `python manage.py startapp myapp`
   c) `django startapp myapp`
   d) `python startapp myapp`

---

## **Section 2 — HTML Forms & HTTP in Django**

6. Which HTTP method should be used when submitting sensitive form data?
7. Explain the difference between GET and POST requests.
8. What attribute of the `<form>` tag specifies where to send the form data?
9. Fill in the blank: `<input type="email">` ensures that the user enters a _______.
10. Which HTTP status code indicates that a form submission was successfully processed?

---

## **Section 3 — Django Forms in Practice**

11. What is the difference between `forms.Form` and `forms.ModelForm`?
12. True or False: `ModelForm` automatically validates fields based on model constraints.
13. What is the purpose of the `clean_<field>()` method in a Django form?
14. Fill in the blank: To display errors in a Django template, use `{{ form.______ }}`.
15. Name two ways to customize the rendering of a form field in Django.

---

## **Section 4 — Advanced Form Handling**

16. What is `form.is_valid()` used for?
17. Explain the difference between `form.cleaned_data` and `form.errors`.
18. How do you handle file uploads using Django forms?
19. True or False: CSRF tokens are only necessary for GET requests.
20. Write a short explanation of how to save a `ModelForm` instance to the database.

---

# **📌 Answer Key — Post-Course Assessment**

### **Section 1 — Python & Django Fundamentals**

1. Returns a human-readable string representation of the model instance.
2. c) ListField
3. Starts the Django development server to serve the project locally.
4. False — Django uses the MTV (Model-Template-View) pattern.
5. b) `python manage.py startapp myapp`

---

### **Section 2 — HTML Forms & HTTP in Django**

6. POST
7. GET appends data to the URL (not secure, limited data); POST sends data in the request body (more secure, larger payload).
8. `action`
9. valid email address
10. 200 (success) or 302 (redirect, depending on implementation)

---

### **Section 3 — Django Forms in Practice**

11. `forms.Form` is standalone; `forms.ModelForm` is tied to a Django model and can auto-generate fields.
12. True
13. To perform custom validation for a specific field.
14. errors
15. Using **widgets** or **template rendering** with `as_p`, `as_table`, or custom HTML.

---

### **Section 4 — Advanced Form Handling**

16. Checks if the submitted form data passes all validation rules.
17. `form.cleaned_data` contains validated and cleaned input; `form.errors` contains any validation errors.
18. Use `forms.FileField` or `forms.ImageField` in the form and ensure the view handles `request.FILES`.
19. False — CSRF tokens are required for POST (or other state-changing requests).
20. Call `form.save()` on a valid `ModelForm` instance to save it to the database.

