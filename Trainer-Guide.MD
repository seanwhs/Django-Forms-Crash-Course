# 📘 **TRAINER GUIDE — Django Forms Crash Course**

**Total Duration:** 6 hours
**Audience:** Beginner–Intermediate Django learners
**Format:** Instructor-led (in-person or virtual)

---

# **1. Session Overview**

| Module | Topic                             | Duration  |
| ------ | --------------------------------- | --------- |
| 1      | Intro to Django Forms             | 1 hr      |
| 2      | Fields, Widgets, Validation       | 1.5 hr    |
| 3      | ModelForms                        | 1 hr      |
| 4      | Forms in Views (FBV/CBV)          | 1 hr      |
| 5      | Advanced: Formsets & File Uploads | 1 hr      |
| 6      | Security + Mini Project           | 30–60 min |

---

# **2. Trainer Preparation**

### **Before the class**

✔ Prepare a Django project skeleton
✔ Pre-create sample models (BlogPost, Photo, Task, SubTask)
✔ Ensure students have Python + Django installed
✔ Share starter repo (optional)
✔ Test live demos
✔ Prepare any handouts (learner guide, cheat sheet)

### **Environment Setup**

* Use VS Code or PyCharm for projection
* Use a clean virtual environment
* Optional: use `python manage.py runserver` with auto-reload

---

# **3. Delivery Tips for Trainers**

### **General**

* Code slowly and verbally explain *why* each step is done
* Show errors deliberately (e.g., missing `csrf_token`)
* Regularly engage students with short questions
* Check understanding after each demo

### **Pacing**

* Absolute beginners: go slow in Modules 1–2
* Experienced Python users: spend more time on ModelForms & Formsets

### **Signals students are stuck**

* Their form renders but errors don’t show
* `form.is_valid()` always returns False
* File uploads don’t work (usually missing enctype)
* ModelForm not saving (wrong fields list)

Trainer note: Keep a list of common errors ready for quick debugging.

---

# **4. Module-by-Module Trainer Guide**

---

# ⭐ **Module 1 — Introduction to Django Forms (60 min)**

### **Learning Objectives**

* Understand what Django forms do
* Build a simple form and render it

### **Trainer Notes**

* Keep this module conceptual; avoid overwhelming with code
* Emphasize the difference between HTML forms and Django forms
* Show what happens **with** and **without** Django’s form system

### **Demo**

ContactForm creation
Rendering in template: `{{ form.as_p }}`

### **Student Activity**

Build a FeedbackForm (3–5 fields)

### **Checkpoint Questions**

* What problems do forms solve?
* Why do we need CSRF tokens?
* What is the difference between a field and a widget?

---

# ⭐ **Module 2 — Fields, Widgets, Validation (90 min)**

### **Learning Objectives**

* Use various field types
* Customize form widgets
* Write custom validations

### **Trainer Notes**

* Show examples of common fields
* Explain the validation flow clearly:
  `form.is_valid()` → field clean → form clean

### **Demo**

Signup form with password confirmation validation

### **Student Activity**

Students add:

* Minimum password length
* Email domain restriction
* Custom placeholders

### **Common Pitfall to Demonstrate**

* Forgetting to return cleaned data
* Raising ValidationError incorrectly

Trainer tip: Ask students to intentionally break their validation.

### **Checkpoint Questions**

* What’s the difference between `clean_<field>` and `clean()`?
* How does Django display error messages?

---

# ⭐ **Module 3 — ModelForms (60 min)**

### **Learning Objectives**

* Use ModelForms to interact with database
* Save and update model instances

### **Trainer Notes**

* Stress that ModelForms reduce duplication
* Show what a Form version of BlogPostForm would look like
* Explain the Meta class thoroughly

### **Demo**

BlogPostForm with fields + widgets

### **Student Activity**

Build a ProductForm for a Product model

### **Checkpoint Questions**

* What happens if you use `fields = "__all__"`?
* When do you use `commit=False`?

---

# ⭐ **Module 4 — Forms in Views (60 min)**

### **Learning Objectives**

* Handle GET and POST in views
* Understand PRG (Post-Redirect-Get)
* Use FormView, CreateView, UpdateView

### **Trainer Notes**

* Show both FBV and CBV methods
* Explain why CBVs reduce boilerplate
* Demonstrate how validation errors redisplay automatically

### **Demo**

FBV → CBV conversion

### **Student Activity**

Convert a simple create view to a CreateView

### **Checkpoint Questions**

* Why do we redirect after POST?
* How does Django bind data to a form?

---

# ⭐ **Module 5 — Advanced Forms (60 min)**

### **Learning Objectives**

* Build formsets and inline formsets
* Implement file uploads

### **Trainer Notes**

* Mention real-life use cases (e.g., multiple image upload)
* Live demo the enctype mistake (very effective teaching moment)
* Warn students formsets are conceptually harder—pace slowly

### **Demo Ideas**

* Inline formset: BlogPost + Photo
* File upload form

### **Student Activity**

Create a formset to add multiple subtasks to a feature/task

### **Checkpoint Questions**

* What is the difference between a formset and an inline formset?
* Why do file uploads require special handling?

---

# ⭐ **Module 6 — Security & Mini Project (30–60 min)**

### **Learning Objectives**

* Implement secure form handling
* Apply all learned concepts to a final project

### **Security Topics**

* CSRF
* Avoid exposing sensitive fields
* XSS and escaping output
* Server-side validation

### **Mini Project**

**Task Manager**

* Create task
* Add subtasks (inline formset)
* Upload attachments
* Display validation errors
* Redirect on success

Trainer note: Provide optional scaffolding to weaker groups.

### **Assessment Criteria**

* No server errors
* Subtasks save correctly
* No missing CSRF token
* File uploads work
* Clean UI and correct data handling

---

# **5. Trainer Troubleshooting Guide**

| Issue                       | Cause                        | Fix                                                      |
| --------------------------- | ---------------------------- | -------------------------------------------------------- |
| Form doesn't display errors | Template missing error block | Add `{{ form.non_field_errors }}` + `{{ field.errors }}` |
| File upload not working     | Missing enctype              | Add `enctype="multipart/form-data"`                      |
| ModelForm not saving        | Wrong fields list            | Check Meta.fields                                        |
| `is_valid()` always False   | Wrong POST names             | Check `<input name="...">`                               |
| Duplicate subtasks          | Missing `instance=`          | Ensure formset uses parent instance                      |

---

# **6. Trainer Assessment Tools**

### **Quick Quizzes**

* Difference between Form and ModelForm
* Purpose of widgets
* Clean method roles
* PRG pattern
* Inline formset use cases

### **Short Practical Checks**

* Ask students to add a custom validator
* Ask them to bind initial data
* Ask them to save ModelForm with `commit=False`

### **Final Project Review Checklist**

✔ Does the form validate?
✔ Errors display properly?
✔ Formsets save children?
✔ No security mistakes?
✔ Code is readable and structured?

---

# **7. Post-Training Recommendations**

Provide learners with:

* Project extension ideas
* REST Framework introduction
* HTMX form enhancement
* Admin form customization

Encourage building:

* Profile edit page
* Multi-step onboarding form
* Image gallery manager

