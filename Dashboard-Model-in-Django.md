

This document provides an overview of the `Dashboard` model implemented in Django. The `Dashboard` model is designed to store and manage user-specific dashboard data, including login times, notifications, and task statuses.

---

### **Dashboard**

The `Dashboard` model associates a dashboard with a single user and tracks key metrics related to the user's activity.

#### **Fields**

- **`user`** (`OneToOneField`):
  - Links the dashboard to a specific user from Django's built-in `User` model.
  - Ensures a one-to-one relationship between the user and their dashboard.

- **`last_login_time`** (`DateTimeField`):
  - Records the user's last login time.
  - Can be blank or null if no login has occurred.

- **`notifications_count`** (`PositiveIntegerField`):
  - Tracks the number of unread notifications for the user.
  - Defaults to `0`.

- **`tasks_pending`** (`PositiveIntegerField`):
  - Tracks the number of tasks assigned to the user that are still pending.
  - Defaults to `0`.

- **`tasks_completed`** (`PositiveIntegerField`):
  - Tracks the number of tasks completed by the user.
  - Defaults to `0`.

#### **Methods**

- **`__str__`**:
  - Returns a string representation of the dashboard in the format: `"<username>'s Dashboard"`.

---

### **Usage Scenarios**

1. **User Activity Tracking**:
   - Monitor user activity, such as login times and task statuses.
2. **Notification Management**:
   - Track and display the number of unread notifications for the user.
3. **Dashboard Personalization**:
   - Provide a personalized dashboard experience based on user-specific data.

---

### **Admin Configuration**

To manage dashboards effectively in the Django admin interface:

- **Register the `Dashboard` model**:
  ```python
  from django.contrib import admin
  from .models import Dashboard

  @admin.register(Dashboard)
  class DashboardAdmin(admin.ModelAdmin):
      list_display = ('user', 'last_login_time', 'notifications_count', 'tasks_pending', 'tasks_completed')
      search_fields = ('user__username',)
      list_filter = ('last_login_time',)
  ```

---

### **Example Queries**

- **Get a User's Dashboard**:
  ```python
  from dashboard.models import Dashboard

  user_dashboard = Dashboard.objects.get(user__username='john_doe')
  print(user_dashboard.notifications_count)
  ```

- **Update Notifications Count**:
  ```python
  user_dashboard.notifications_count += 1
  user_dashboard.save()
  ```

---

This model provides a flexible and scalable structure for implementing user dashboards in a Django application.

