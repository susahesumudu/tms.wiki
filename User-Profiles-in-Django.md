

This document provides a detailed overview of the `BaseProfile` and its derived models implemented in Django. These models allow for the creation and management of user profiles for students, teachers, staff, and parents, each with specific fields tailored to their roles.

---

### **BaseProfile**

The `BaseProfile` is an abstract model that defines fields and methods common to all user profiles.

#### **Fields**:
- **`user`** (`OneToOneField`): Links each profile to a `User` instance.
- **`gender`** (`CharField`): Gender of the user. Choices:
  - `M`: Male
  - `F`: Female
  - `O`: Other
- **`bio`** (`TextField`): A short biography of the user.
- **`address`** (`CharField`): The user’s address.
- **`phone_number`** (`CharField`): The user’s contact number.
- **`date_of_birth`** (`DateField`): The user’s date of birth.
- **`avatar`** (`ImageField`): An optional profile picture uploaded to the `avatars/` directory.

#### **Meta Options**:
- **`abstract`**: True. This model is not created as a table in the database.

#### **Methods**:
- **`__str__`**: Returns the username of the associated `User`.

---

### **StudentProfile**

The `StudentProfile` model extends `BaseProfile` and adds fields specific to students.

#### **Fields**:
- **`final_grade`** (`CharField`): Final grade of the student.
- **`certificate_no`** (`CharField`): Certificate number issued to the student.
- **`is_certificate_issued`** (`BooleanField`): Indicates if the certificate has been issued.
- **`is_payment_completed`** (`BooleanField`): Indicates if the payment is completed.
- **`final_marks`** (`PositiveIntegerField`): Final marks obtained.
- **`module_marks`** (`PositiveIntegerField`): Marks obtained in modules.
- **`task_marks`** (`PositiveIntegerField`): Marks obtained in tasks.
- **`completed_total_mod`** (`PositiveIntegerField`): Total number of completed modules.
- **`completed_total_task`** (`PositiveIntegerField`): Total number of completed tasks.
- **`completed_total_activity`** (`PositiveIntegerField`): Total number of completed activities.
- **`is_completed_total_tasks`** (`BooleanField`): Indicates if all tasks are completed.
- **`industry_experience`** (`PositiveIntegerField`): Industry experience in years.
- **`linkedin`** (`URLField`): LinkedIn profile URL.
- **`github`** (`URLField`): GitHub profile URL.
- **`twitter`** (`URLField`): Twitter profile URL.

---

### **TeacherProfile**

The `TeacherProfile` model extends `BaseProfile` and adds fields specific to teachers.

#### **Fields**:
- **`subject_specialty`** (`CharField`): Teacher's subject specialty.
- **`years_of_experience`** (`PositiveIntegerField`): Years of teaching experience.
- **`basic_salary`** (`DecimalField`): Basic salary of the teacher (default: `0.00`).

---

### **StaffProfile**

The `StaffProfile` model extends `BaseProfile` and adds fields specific to staff members.

#### **Fields**:
- **`department`** (`CharField`): Department of the staff member.

---

### **ParentProfile**

The `ParentProfile` model extends `BaseProfile` and adds fields specific to parents.

#### **Fields**:
- **`children_count`** (`PositiveIntegerField`): Number of children the parent has.
- **`students`** (`ManyToManyField`): Links the parent to students. The `limit_choices_to` option restricts selection to users in the `Student` group.

---

### **Usage Scenarios**

1. **Student Management**:
   - Track students' performance, certificates, and activities.
2. **Teacher Management**:
   - Record subject specialties, teaching experience, and salary details.
3. **Staff Management**:
   - Maintain records of staff members and their departments.
4. **Parent-Student Linkage**:
   - Establish relationships between parents and students for communication.

---

### **Admin Configuration**

Each profile can be managed in the Django admin panel with appropriate configurations. Ensure the models are registered for easy management.

---

This structure ensures flexibility, scalability, and clean separation of concerns for managing user roles in your application.

