

This document provides an overview of the views implemented for user authentication and profile management, including login, logout, signup, profile updates, and profile details.

---

### **LoginView**

#### **Purpose**
Handles user authentication and login functionality.

#### **Key Attributes**
- **`template_name`**: `accounts/login.html`
- **`form_class`**: `LoginForm`
- **`success_url`**: Redirects to the dashboard on successful login.

#### **Methods**
- **`form_valid`**:
  - Authenticates the user with the provided credentials.
  - Logs in the user if authentication is successful.
  - Adds an error message if credentials are invalid.

---

### **LogoutView**

#### **Purpose**
Logs out the user and redirects to the login page.

#### **Key Attributes**
- Requires the user to be logged in (`LoginRequiredMixin`).

#### **Methods**
- **`get`**:
  - Logs out the user.
  - Redirects to the login page.

---

### **SignupView**

#### **Purpose**
Handles user registration and account creation.

#### **Key Attributes**
- **`template_name`**: `accounts/signup.html`
- **`form_class`**: `SignupForm`
- **`success_url`**: Redirects to the login page after successful signup.

#### **Methods**
- **`form_valid`**:
  - Saves the new user with a hashed password.

---

### **ProfileUpdateView**

#### **Purpose**
Allows users to update their profile information.

#### **Key Attributes**
- **`template_name`**: `accounts/profile_update.html`
- **`success_url`**: Redirects to the profile detail page after editing.

#### **Methods**
- **`get_object`**:
  - Fetches the profile object based on the user and profile type (teacher, student, staff, or parent).
- **`get_form_class`**:
  - Returns the appropriate form class for the profile type.
- **`form_valid`**:
  - Saves the updated profile data.

---

### **ProfileDetailView**

#### **Purpose**
Displays the details of the logged-in user’s profile.

#### **Key Attributes**
- **`template_name`**: `accounts/profile_detail.html`
- **`context_object_name`**: `profile`

#### **Methods**
- **`get_object`**:
  - Determines the user’s group (Teacher, Student, Staff, Parent).
  - Fetches the corresponding profile object.
  - Raises `Http404` if the profile is not found.
- **`get_context_data`**:
  - Adds `profile_type` and `profile_edit_url` to the context for use in templates.

---

### **URL Patterns**

Ensure the following URL patterns are defined for these views:

```python
from django.urls import path
from .views import LoginView, LogoutView, SignupView, ProfileUpdateView, ProfileDetailView

urlpatterns = [
    path('login/', LoginView.as_view(), name='login'),
    path('logout/', LogoutView.as_view(), name='logout'),
    path('signup/', SignupView.as_view(), name='signup'),
    path('profile/<str:profile_type>/edit/', ProfileUpdateView.as_view(), name='profile_edit'),
    path('profile/', ProfileDetailView.as_view(), name='profile_detail'),
]
```

---

### **Usage Scenarios**

1. **Login and Logout**:
   - Authenticate users and manage sessions.
2. **User Registration**:
   - Allow users to create accounts.
3. **Profile Management**:
   - Enable users to view and edit their profile details.

---

### **Admin Configuration**

To manage profiles in the Django admin interface:

```python
from django.contrib import admin
from .models import StudentProfile, TeacherProfile, StaffProfile, ParentProfile

admin.site.register(StudentProfile)
admin.site.register(TeacherProfile)
admin.site.register(StaffProfile)
admin.site.register(ParentProfile)
```

---

This implementation ensures a flexible and scalable approach to user authentication and profile management, catering to different user roles within the application.

