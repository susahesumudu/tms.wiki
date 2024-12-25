

This document provides a detailed overview of the models implemented to manage courses, modules, tasks, sessions, and activities within a Django application.

---

### **Course**

The `Course` model represents a single course with its details such as delivery mode, duration, and associated costs.

#### **Fields**:
- **`course_name`** (`CharField`): Unique name of the course.
- **`course_code`** (`CharField`): Unique code of the course.
- **`entry_qualification`** (`CharField`): Entry qualifications for the course.
- **`medium`** (`CharField`): Medium of instruction (e.g., Sinhala, English).
- **`course_duration_months`** (`PositiveIntegerField`): Duration of the course in months.
- **`delivery_mode`** (`CharField`): Delivery mode (classroom, online, blended).
- **`course_mode`** (`CharField`): Mode of the course (full-time, part-time).
- **`curriculum_availability`** (`BooleanField`): Indicates if the curriculum is available.
- **`no_of_batches_per_year`** (`PositiveIntegerField`): Number of batches offered per year.
- **`max_students_per_batch`** (`PositiveIntegerField`): Maximum number of students per batch.
- **`course_fee`** (`DecimalField`): Fee for the course.
- **`course_cost`** (`DecimalField`): Cost of running the course.
- **`is_active`** (`BooleanField`): Indicates if the course is active.
- **`theory_hrs`** (`PositiveIntegerField`): Total theory hours.
- **`practical_hrs`** (`PositiveIntegerField`): Total practical hours.
- **`created_at`** (`DateTimeField`): Timestamp for creation.
- **`updated_at`** (`DateTimeField`): Timestamp for the last update.

#### **Methods**:
- **`__str__`**: Returns the course name.

---

### **Module**

The `Module` model represents a subdivision of a course, containing details about its duration and associated costs.

#### **Fields**:
- **`course`** (`ForeignKey`): Links the module to a specific course.
- **`module_name`** (`CharField`): Name of the module.
- **`moduel_code`** (`CharField`): Unique code of the module.
- **`theory_hours`** (`PositiveIntegerField`): Theory hours for the module.
- **`practical_hours`** (`PositiveIntegerField`): Practical hours for the module.
- **`module_cost`** (`DecimalField`): Cost associated with the module.
- **`module_duration_weeks`** (`PositiveIntegerField`): Duration of the module in weeks.
- **`created_at`** (`DateTimeField`): Timestamp for creation.
- **`updated_at`** (`DateTimeField`): Timestamp for the last update.

#### **Methods**:
- **`__str__`**: Returns the module name.

---

### **Task**

The `Task` model represents a unit within a module, specifying the required hours and associated costs.

#### **Fields**:
- **`module`** (`ForeignKey`): Links the task to a specific module.
- **`task_name`** (`CharField`): Name of the task.
- **`task_code`** (`CharField`): Unique code for the task.
- **`theory_hours`** (`PositiveIntegerField`): Theory hours for the task.
- **`practical_hours`** (`PositiveIntegerField`): Practical hours for the task.
- **`task_cost`** (`DecimalField`): Cost associated with the task.
- **`task_duration_days`** (`PositiveIntegerField`): Duration of the task in days.
- **`created_at`** (`DateTimeField`): Timestamp for creation.
- **`updated_at`** (`DateTimeField`): Timestamp for the last update.

#### **Methods**:
- **`__str__`**: Returns a combination of task code and name.

---

### **Session**

The `Session` model defines specific learning sessions within a task.

#### **Fields**:
- **`session_type`** (`CharField`): Type of session (Knowledge-Based, Hands-On, Integrated).
- **`session_minutes`** (`PositiveIntegerField`): Duration of the session in minutes.
- **`session_cost`** (`DecimalField`): Cost of the session (optional).

#### **Methods**:
- **`__str__`**: Returns the session type and duration.
- **`clean`**: Ensures the session cost is not negative.

---

### **Activity**

The `Activity` model represents specific activities associated with tasks.

#### **Fields**:
- **`task`** (`ForeignKey`): Links the activity to a specific task.
- **`activity_name`** (`CharField`): Name of the activity.
- **`activity_code`** (`CharField`): Unique code for the activity.
- **`session`** (`ForeignKey`): Links the activity to a session.
- **`activity_type`** (`CharField`): Category of the activity (e.g., Technical Knowledge, Skill Development).
- **`activity_cost`** (`DecimalField`): Cost associated with the activity.
- **`no_of_sessions`** (`PositiveIntegerField`): Number of sessions in the activity.
- **`created_at`** (`DateTimeField`): Timestamp for creation.
- **`updated_at`** (`DateTimeField`): Timestamp for the last update.

#### **Methods**:
- **`__str__`**: Returns the activity code and name.

---

### **Relationships and Hierarchy**
1. **Course**:
   - Contains multiple **Modules**.
2. **Module**:
   - Contains multiple **Tasks**.
3. **Task**:
   - Contains multiple **Activities**.
4. **Activity**:
   - Associated with a single **Session**.

---

### **Usage Scenarios**
- **Course Management**:
  - Define and manage courses, including their duration, fees, and mode of delivery.
- **Module and Task Breakdown**:
  - Organize courses into modules and further into tasks for detailed curriculum management.
- **Session and Activity Tracking**:
  - Track individual learning sessions and activities within tasks.

---

### **Admin Configuration**
These models can be registered and managed in the Django admin interface. Proper configurations can include search fields, filters, and list displays to simplify management.

