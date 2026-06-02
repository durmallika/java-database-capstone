## Smart Clinic Management System Schema Design

## MySQL Database Design

### Table: patients
- id: INT, Primary Key, Auto Increment
- name: VARCHAR(255), Not Null
- date_of_birth: DATE, Not Null
- email: VARCHAR(255), Not Null, Unique
- phone: VARCHAR(20), Not Null, Unique
- address: TEXT

  ### Table: doctors
- id: INT, Primary Key, Auto Increment
- name: VARCHAR(255), Not Null
- specialization: VARCHAR(255), Not Null
- email: VARCHAR(255), Not Null, Unique
- phone: VARCHAR(20), Not Null, Unique
- available_hours: TEXT

### Table: appointments
- id: INT, Primary Key, Auto Increment
- doctor_id: INT, Foreign Key → doctors(id)
- patient_id: INT, Foreign Key → patients(id)
- appointment_time: DATETIME, Not Null
- status: INT (0 = Scheduled, 1 = Completed, 2 = Cancelled)

### Table: admin
- id: INT, Primary Key, Auto Increment
- username: VARCHAR(255), Not Null, Unique
- password: VARCHAR(255), Not Null

### Table: clinic_locations
- id: INT, Primary Key, Auto Increment
- name: VARCHAR(255), Not Null
- address: TEXT, Not Null

### Table: payments
- id: INT, Primary Key, Auto Increment
- patient_id: INT, Foreign Key → patients(id)
- amount: DECIMAL(10, 2), Not Null
- payment_date: DATETIME, Not Null
- payment_method: VARCHAR(50), Not Null


--Section-Two----

## MongoDB Collection Design

### Overview
This document describes the MongoDB collection design for the Smart Clinic Management System.

The schema includes collections for:

- Prescriptions
- Feedback
- Logs## MongoDB Collection Design
- Messages


[MongoDB collections use flexible JSON-like document structures and support nested objects and arrays where appropriate.]

---

## Collection: prescriptions

```json
{
"_id": "ObjectId('6658b454e9f12c001ab34567')",
"appointmentId": 23,
"patient": {
"patientId": 105,
"fullName": "Bob Fay",
"dateOfBirth": "1992-04-12"
},
"doctor": {
"doctorId": 12,
"fullName": "Dr. Sarah Wilson",
"specialization": "General Medicine"
},
"medications": [
{
"medication": "Tylenol",
"dosage": "300mg",
"frequency": "Every 8 hours",
"durationDays": 5,
"refillCount": 1
},
{
"medication": "Vitamin C",
"dosage": "500mg",
"frequency": "Once Daily",
"durationDays": 14,
"refillCount": 0
}
],
"doctorsNotes": "Take medications after meals.",
"pharmacy": {
"name": "CVS Pharmacy",
"location": "East Avenue",
"contactNumber": "+1-555-223-8899"
},
"status": "Active",
"createdAt": "2026-05-16T10:45:00Z",
"updatedAt": "2026-05-16T11:15:00Z"
}
```

---

## Collection: feedback

```json
{
"_id": "ObjectId('6658b454e9f12c001ab35111')",
"appointmentId": 23,
"patient": {
"patientId": 105,
"fullName": "Bob Fay"
},
"doctor": {
"doctorId": 12,
"fullName": "Dr. Sarah Wilson"
},
"ratings": {
"overall": 5,
"communication": 5,
"cleanliness": 4,
"waitTime": 3
},
"comments": "Doctor was very professional and helpful.",
"wouldRecommend": true,
"submittedAt": "2026-05-16T14:30:00Z",
"status": "Published"
}
```

---

## Collection: logs

```json
{
"_id": "ObjectId('6658b454e9f12c001ab35999')",
"eventType": "LOGIN",
"severity": "INFO",
"user": {
"userId": 1,
"role": "Admin",
"name": "System Administrator"
},
"activity": {
"action": "User Login",
"description": "Admin user logged into the dashboard successfully."
},
"request": {
"ipAddress": "192.168.1.20",
"device": "Chrome Browser",
"operatingSystem": "Windows 11"
},
"status": "Success",
"createdAt": "2026-05-16T15:10:00Z"
}
```

---

## Collection: messages

```json
{
"_id": "ObjectId('6658b454e9f12c001ab34991')",
"conversationId": "CONV-1001",
"sender": {
"userId": 12,
"role": "Doctor",
"name": "Dr. Sarah Wilson"
},
"receiver": {
"userId": 105,
"role": "Patient",
"name": "Bob Fay"
},
"message": {
"text": "Please remember to take your medication twice daily.",
"attachments": [
{
"fileName": "prescription.pdf",
"fileUrl": "/uploads/prescription.pdf",
"fileType": "application/pdf"
}
]
},
"isRead": true,
"readAt": "2026-05-16T13:00:00Z",
"sentAt": "2026-05-16T12:55:00Z"
}
```

### Collection: filedUpload

```json
{
  "_id": "ObjectId('64file789xyz')",
  "uploadedBy": "patient_102",
  "relatedTo": {
    "type": "appointment",
    "id": 51
  },
  "fileName": "someRANDOMNAME.png",
  "fileType": "image/png",
  "uploadDate": "2025-06-04T09:00:00Z",
  "url": "https://someS3bucket/someRANDOMNAME.png",
  "description": "Chest X-ray for follow-up consultation",
  "tags": ["xray", "diagnostic", "chest"]
}
```



---

# Collection Relationships Summary

| Collection | Related Entities |
|---|---|
| prescriptions | appointments, patients, doctors |
| messages | doctors, patients, admin users |
| feedback | appointments, patients, doctors |
| logs | admin users, doctors, patients |

---
----------------------------------



