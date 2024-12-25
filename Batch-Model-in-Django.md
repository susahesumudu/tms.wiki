

This document provides an overview of the `Batch` model implemented in Django. The `Batch` model manages the grouping of students and teachers into specific course batches, along with associated metadata such as dates and capacities.

---

### **Batch**

The `Batch` model associates a batch with a specific course and tracks key details like start and end dates, maximum students, and the relationships with students and teachers.

#### **Fields**

- **`course`** (`OneToOneField`):
  - Links the batch to a specific course from the `Course` model.
  - Ensures a one-to-one relationship between a course and its batch.

- **`batch_code`** (`CharField`):
  - A unique code representing the batch.

- **`description`** (`TextField`):
  - Optional field for additional details about the batch.

- **`created_at`** (`DateTimeField`):
  - Automatically records the timestamp when the batch is created.

- **`from_date`** (`DateField`):
  - The start date of the batch.

- **`to_date`** (`DateField`):
  - The end date of the batch. Automatically calculated based on the course duration if not provided.

- **`max_students`** (`PositiveIntegerField`):
  - The maximum number of students allowed in the batch.

- **`added_students`** (`PositiveIntegerField`):
  - Tracks the number of students currently added to the batch.

- **`lock_date`** (`DateField`):
  - The lock date for the batch. Automatically calculated as 75 days after the start date if not provided.

- **`students`** (`ManyToManyField`):
  - Links the batch to students (from the `User` model) with the `related_name` set to `batches_as_student`.

- **`teachers`** (`ManyToManyField`):
  - Links the batch to teachers (from the `User` model) with the `related_name` set to `batches_as_teacher`.

---

#### **Methods**

- **`__str__`**:
  - Returns the batch code as a string representation.

- **`save`**:
  - Overrides the default save method to:
    - Auto-calculate the `to_date` field based on the `from_date` and course duration.
    - Auto-calculate the `lock_date` field as 75 days after the `from_date` if not provided.

---

### **Usage Scenarios**

1. **Batch Management**:
   - Track and manage details about course batches, including start and end dates, and capacity.

2. **Student and Teacher Assignment**:
   - Assign students and teachers to specific batches using the `students` and `teachers` relationships.

3. **Date Calculations**:
   - Automatically calculate `to_date` and `lock_date` based on the start date and course details.

---

### **Admin Configuration**

To manage batches effectively in the Django admin interface:

```python
from django.contrib import admin
from .models import Batch

@admin.register(Batch)
class BatchAdmin(admin.ModelAdmin):
    list_display = ('batch_code', 'course', 'from_date', 'to_date', 'max_students', 'added_students', 'lock_date')
    search_fields = ('batch_code', 'course__course_name')
    list_filter = ('from_date', 'to_date')
    ordering = ('from_date',)
```

---

### **Example Queries**

- **Get a Batch by Code**:
  ```python
  from batches.models import Batch

  batch = Batch.objects.get(batch_code='BATCH001')
  print(batch)
  ```

- **Add a Student to a Batch**:
  ```python
  user = User.objects.get(username='student1')
  batch.students.add(user)
  batch.save()
  ```

- **Calculate Remaining Capacity**:
  ```python
  remaining_capacity = batch.max_students - batch.added_students
  print(remaining_capacity)
  ```

---

This model provides a comprehensive structure for managing course batches, including automated date calculations and robust relationships with students and teachers.

