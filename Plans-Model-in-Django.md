### 

This document provides an overview of the hierarchical plan models implemented in Django. These models are designed to organize and manage planning structures for courses, training, weekly schedules, lessons, and activities.

---

### **MainPlan**

The `MainPlan` model serves as the base class for all other plan models, providing common fields and methods for defining plans.

#### **Fields**
- **`name`** (`CharField`):
  - Unique name of the plan.
- **`start_date`** (`DateField`):
  - Start date of the plan.
- **`end_date`** (`DateField`):
  - End date of the plan.
- **`no_weeks`** (`PositiveIntegerField`):
  - Number of weeks in the plan.
- **`no_days`** (`PositiveIntegerField`):
  - Number of days in the plan.
- **`no_sessions`** (`PositiveIntegerField`):
  - Number of sessions in the plan.
- **`no_theory_hrs`** (`PositiveIntegerField`):
  - Total theory hours in the plan.
- **`no_practical_hrs`** (`PositiveIntegerField`):
  - Total practical hours in the plan.

#### **Methods**
- **`__str__`**:
  - Returns the name of the plan.

---

### **LessonPlan**

The `LessonPlan` model represents individual lessons within a plan.

#### **Fields**
- **`activity`** (`ForeignKey`):
  - Links the lesson to a specific activity.
- **`no_minutes`** (`PositiveIntegerField`):
  - Number of minutes allocated for the lesson.

#### **Methods**
- **`__str__`**:
  - Returns the name of the lesson plan.

---

### **WeeklyPlan**

The `WeeklyPlan` model represents weekly plans for tasks and lessons.

#### **Fields**
- **`task`** (`ForeignKey`):
  - Links the weekly plan to a specific task.
- **`lesson_plan`** (`ForeignKey`):
  - Links the weekly plan to its associated lesson plan.
- **`total_hours`** (`PositiveIntegerField`):
  - Total hours allocated for the week.
- **`total_minutes`** (`PositiveIntegerField`):
  - Total minutes allocated for the week.

#### **Methods**
- **`__str__`**:
  - Returns the name of the weekly plan.

---

### **TrainingPlan**

The `TrainingPlan` model organizes weekly plans into a training structure.

#### **Fields**
- **`module`** (`ForeignKey`):
  - Links the training plan to a specific module.
- **`weekly_plan`** (`ForeignKey`):
  - Links the training plan to its associated weekly plan.
- **`no_months`** (`PositiveIntegerField`):
  - Number of months allocated for the training plan.

#### **Methods**
- **`__str__`**:
  - Returns the name of the training plan.

---

### **CoursePlan**

The `CoursePlan` model represents the highest-level plan, linking courses to training plans.

#### **Fields**
- **`course`** (`ForeignKey`):
  - Links the course plan to a specific course.
- **`training_plan`** (`ForeignKey`):
  - Links the course plan to its associated training plan.
- **`no_months`** (`PositiveIntegerField`):
  - Number of months allocated for the course plan.

#### **Methods**
- **`__str__`**:
  - Returns the name of the course plan.

---

### **Relationships and Hierarchy**

1. **CoursePlan**:
   - Links courses to training plans.
2. **TrainingPlan**:
   - Organizes weekly plans into a training structure.
3. **WeeklyPlan**:
   - Links tasks and lesson plans into weekly schedules.
4. **LessonPlan**:
   - Represents individual lessons associated with specific activities.
5. **Activity**:
   - Defines the activities for lessons and tasks.

---

### **Usage Scenarios**

1. **Course Management**:
   - Define high-level plans for courses, including training and weekly schedules.
2. **Training Structuring**:
   - Organize modules into structured training plans.
3. **Weekly Scheduling**:
   - Break down tasks and lessons into manageable weekly plans.
4. **Lesson Planning**:
   - Allocate specific time for lessons and their associated activities.

---

### **Admin Configuration**

To manage plans effectively in the Django admin interface:

```python
from django.contrib import admin
from .models import MainPlan, LessonPlan, WeeklyPlan, TrainingPlan, CoursePlan

@admin.register(MainPlan)
class MainPlanAdmin(admin.ModelAdmin):
    list_display = ('name', 'start_date', 'end_date', 'no_weeks', 'no_days')
    search_fields = ('name',)
    list_filter = ('start_date', 'end_date')
    ordering = ('start_date',)

@admin.register(LessonPlan)
class LessonPlanAdmin(admin.ModelAdmin):
    list_display = ('name', 'activity', 'no_minutes')
    search_fields = ('name', 'activity__activity_name')
    list_filter = ('start_date', 'end_date')
    ordering = ('start_date',)

@admin.register(WeeklyPlan)
class WeeklyPlanAdmin(admin.ModelAdmin):
    list_display = ('name', 'task', 'total_hours', 'total_minutes')
    search_fields = ('name', 'task__task_name')
    list_filter = ('start_date', 'end_date')
    ordering = ('start_date',)

@admin.register(TrainingPlan)
class TrainingPlanAdmin(admin.ModelAdmin):
    list_display = ('name', 'module', 'no_months')
    search_fields = ('name', 'module__module_name')
    list_filter = ('start_date', 'end_date')
    ordering = ('start_date',)

@admin.register(CoursePlan)
class CoursePlanAdmin(admin.ModelAdmin):
    list_display = ('name', 'course', 'no_months')
    search_fields = ('name', 'course__course_name')
    list_filter = ('start_date', 'end_date')
    ordering = ('start_date',)
```

---

This model hierarchy provides a flexible and scalable structure for managing course and training plans in a Django application.

