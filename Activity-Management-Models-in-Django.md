

This document provides an overview of the models implemented for managing various types of activities, submissions, and tracking marks in a Django-based application.

---

### **CommonEfficacyQuestion**

#### **Fields**:
- **`question_text`** (`CharField`): The efficacy question text.
- **`is_active`** (`BooleanField`): Indicates if the question is currently active.

#### **Methods**:
- **`__str__`**: Returns the question text.

---

### **GradingRubric**

#### **Fields**:
- **`criteria`** (`CharField`): The criteria being graded.
- **`description`** (`TextField`): A description of the criteria.
- **`max_points`** (`FloatField`): Maximum points for the criteria.
- **`points_awarded`** (`FloatField`): Points awarded (optional).

#### **Methods**:
- **`__str__`**: Returns the criteria with maximum points.

---

### **Activity**

#### **Fields**:
- **`activity`** (`ForeignKey`): Links to another `Activity` for nested activities.
- **`activity_name`** (`CharField`): Name of the activity.
- **`activity_code`** (`CharField`): Unique code for the activity.
- **`description`** (`TextField`): Detailed description.
- **`activity_type`** (`CharField`): Type of activity (e.g., Exercise, Assignment).
- **`session`** (`ForeignKey`): Related session.
- **`mode`** (`CharField`): Mode of activity (e.g., Online, Physical).
- **`minutes`** (`FloatField`): Duration in minutes.
- **`deadline`** (`DateTimeField`): Submission deadline.
- **`efficacy_questions`** (`ManyToManyField`): Links to `CommonEfficacyQuestion`.

#### **Methods**:
- **`__str__`**: Returns the activity name.

---

### **LearningActivity**

#### **Fields**:
- **`learning_goal`** (`TextField`): The learning goal or outcome.
- **`is_required`** (`BooleanField`): Indicates if the activity is mandatory.

#### **Methods**:
- **`__str__`**: Returns the activity name prefixed with "Learning Activity".

---

### **PracticingActivity**

#### **Fields**:
- **`practice_type`** (`CharField`): Type of practice (e.g., Individual, Group).
- **`is_assessment_related`** (`BooleanField`): Indicates if the activity is related to assessments.

#### **Methods**:
- **`__str__`**: Returns the activity name prefixed with "Practicing Activity".

---

### **AssessmentActivity**

#### **Fields**:
- **`assessment_type`** (`CharField`): Type of assessment (e.g., MCQ, Presentation).
- **`max_marks`** (`FloatField`): Maximum marks for the assessment.

#### **Methods**:
- **`__str__`**: Returns the activity name prefixed with "Assessment Activity".

---

### **Submission**

#### **Fields**:
- **`activity`** (`ForeignKey`): Links to the related activity.
- **`student`** (`ForeignKey`): Links to the submitting student.
- **`submission_file`** (`FileField`): Uploaded submission file.
- **`submitted_at`** (`DateTimeField`): Timestamp for submission.
- **`marks`** (`FloatField`): Marks awarded (optional).
- **`feedback`** (`TextField`): Optional feedback.
- **`end_time`** (`DateTimeField`): End time for the submission.
- **`on_time_completion`** (`BooleanField`): Indicates if the submission was on time.
- **`marks_awarded`** (`FloatField`): Marks awarded for the submission.

#### **Methods**:
- **`duration`**: Calculates the duration between `submitted_at` and `end_time` in hours.
- **`is_achieved_on_time`**: Checks if the submission was achieved on time.
- **`is_late`**: Checks if the submission is late.
- **`__str__`**: Returns a string representing the submission.

---

### **MarksTracker**

#### **Fields**:
- **`students`** (`ForeignKey`): Links to the student user.
- **`daily_marks`** (`FloatField`): Daily marks.
- **`weekly_marks`** (`FloatField`): Weekly marks.
- **`monthly_marks`** (`FloatField`): Monthly marks.
- **`course_wise_marks`** (`FloatField`): Course-wise marks.
- **`final_grade`** (`CharField`): Final grade.
- **`final_assessment_score`** (`FloatField`): Final assessment score.
- **`tasks_completed`** (`IntegerField`): Number of completed tasks.
- **`exercises_completed`** (`IntegerField`): Number of completed exercises.
- **`on_time_completion`** (`BooleanField`): Indicates if tasks are completed on time.
- **`practical_hours`** (`FloatField`): Total practical hours.
- **`theory_hours`** (`FloatField`): Total theory hours.
- **`num_of_prev_attempts`** (`IntegerField`): Number of previous attempts.
- **`industry_training_experience`** (`FloatField`): Industry training experience in years.

#### **Methods**:
- **`__str__`**: Returns the student's name with their marks details.

---

### **Usage Scenarios**
1. **Activity Management**:
   - Create and manage different types of activities (e.g., Learning, Practicing, Assessments).
2. **Submission Tracking**:
   - Track and evaluate student submissions.
3. **Marks Tracking**:
   - Monitor student performance over time.

---

### **Admin Configuration**
These models can be registered and managed in the Django admin interface. Ensure proper configurations are applied for filtering and displaying key fields.

