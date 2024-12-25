### TrainingCenter Model Documentation

This document provides a comprehensive overview of the `TrainingCenter` model implemented in Django. The model is designed to store and manage detailed information about training centers, including their registration details, contact information, and key documents.

---

### **Overview**
The `TrainingCenter` model is a Django ORM class that represents the structure and fields required to manage training center data. It includes attributes such as center name, address, contact details, registration information, and uploaded documents like business registration copies and TVEC registration copies. The model ensures data validation, consistency, and scalability for various applications.

---

### **Fields and Descriptions**

#### **1. center_name**
- **Type**: `CharField`
- **Attributes**:
  - `max_length=200`
  - `help_text="Name of the training center."`
  - `verbose_name="Training Center Name"`
- **Description**: Stores the name of the training center. This field is mandatory and limited to 200 characters.

#### **2. address**
- **Type**: `TextField`
- **Attributes**:
  - `help_text="Address of the training center."`
  - `verbose_name="Address"`
- **Description**: Stores the full address of the training center.

#### **3. contact_number**
- **Type**: `CharField`
- **Attributes**:
  - `max_length=15`
  - `blank=True`
  - `null=True`
  - `help_text="Contact number of the training center."`
  - `verbose_name="Contact Number"`
- **Description**: Stores the contact phone number. This field is optional.

#### **4. email**
- **Type**: `EmailField`
- **Attributes**:
  - `blank=True`
  - `null=True`
  - `help_text="Email address of the training center."`
  - `verbose_name="Email Address"`
- **Description**: Stores the email address for the training center. This field is optional.

#### **5. registration_number**
- **Type**: `CharField`
- **Attributes**:
  - `max_length=50`
  - `unique=True`
  - `help_text="Unique registration number of the training center."`
  - `verbose_name="Registration Number"`
- **Description**: A unique identifier for the training center's registration. This field is mandatory.

#### **6. established_date**
- **Type**: `DateField`
- **Attributes**:
  - `blank=True`
  - `null=True`
  - `help_text="Date when the training center was established."`
  - `verbose_name="Established Date"`
- **Description**: Records the date when the training center was officially established.

#### **7. head_of_center**
- **Type**: `CharField`
- **Attributes**:
  - `max_length=100`
  - `blank=True`
  - `null=True`
  - `help_text="Name of the head of the training center."`
  - `verbose_name="Head of Center"`
- **Description**: Stores the name of the person in charge of the training center. This field is optional.

#### **8. total_capacity**
- **Type**: `PositiveIntegerField`
- **Attributes**:
  - `blank=True`
  - `null=True`
  - `help_text="Total capacity of trainees the center can accommodate."`
  - `verbose_name="Total Capacity"`
- **Description**: Indicates the maximum number of trainees the center can support. This field is optional.

#### **9. specialization**
- **Type**: `CharField`
- **Attributes**:
  - `max_length=200`
  - `blank=True`
  - `null=True`
  - `help_text="Specialization or focus area of the training center."`
  - `verbose_name="Specialization"`
- **Description**: Describes the area of expertise or focus of the training center. This field is optional.

#### **10. contact_person**
- **Type**: `CharField`
- **Attributes**:
  - `max_length=200`
  - `blank=True`
  - `null=True`
  - `help_text="Contact person for inquiries."`
  - `verbose_name="Contact Person"`
- **Description**: Records the name of the person to contact for inquiries. This field is optional.

#### **11. business_reg_no**
- **Type**: `CharField`
- **Attributes**:
  - `max_length=50`
  - `blank=True`
  - `null=True`
  - `help_text="Business Registration Number."`
  - `verbose_name="Business Registration Number"`
- **Description**: Stores the business registration number of the training center. This field is optional.

#### **12. business_reg_copy**
- **Type**: `FileField`
- **Attributes**:
  - `upload_to='br/'`
  - `blank=True`
  - `null=True`
  - `validators=[validate_pdf_extension]`
  - `verbose_name="Business Registration Copy (PDF)"`
  - `help_text="Upload the business registration copy as a PDF file."`
- **Description**: Allows uploading of the business registration document in PDF format. This field is optional.

#### **13. tvec_reg_copy**
- **Type**: `ImageField`
- **Attributes**:
  - `upload_to='tvec/'`
  - `blank=True`
  - `null=True`
  - `validators=[FileExtensionValidator(['jpg', 'jpeg', 'png'])]`
  - `verbose_name="TVEC Registration Copy (Image)"`
  - `help_text="Upload the TVEC registration copy as an image file (JPG, JPEG, or PNG)."`
- **Description**: Allows uploading of the TVEC registration document as an image. This field is optional.

---

### **String Representation**
- **`__str__` Method**:
  - Returns the name of the training center.
  - **Example**: "ABC Training Center"

---

### **Validation**
1. **Business Registration Copy**:
   - Ensures only PDF files are uploaded using the `validate_pdf_extension` function.
2. **TVEC Registration Copy**:
   - Ensures only images in `jpg`, `jpeg`, or `png` formats are uploaded using the `FileExtensionValidator`.

---

### **Admin Customization**
For ease of management, the following configurations are recommended in the admin panel:

1. **List Display**:
   - Show key fields such as `center_name`, `registration_number`, `contact_number`, and `established_date`.
2. **Search Fields**:
   - Enable searching by `center_name`, `registration_number`, and `specialization`.
3. **Filters**:
   - Filter by `established_date` and `specialization`.

---

### **Usage Scenarios**

1. **Training Center Management**:
   - Store and retrieve detailed information about training centers.
2. **Document Management**:
   - Upload and validate business registration and TVEC registration documents.
3. **Contact and Capacity Tracking**:
   - Maintain records of contact details and trainee capacity.

