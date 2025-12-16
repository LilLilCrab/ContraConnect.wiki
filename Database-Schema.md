## Users Collection
## The purpose:
This collection stores account and profile information for users within the ContraConnect application. Each document represents a single user and supports authentication, role identification (homeowner or contractor), verification status, and profile personalization.
Document ID:
uid – Automatically generated unique identifier for the user.

Fields:
- contractor_birthday: timestamp (nullable, applicable to contractors only)
- created_time: timestamp
- display_name: string
- email: string (unique)
- is_homeowner: boolean
- is_verified: boolean
- name_first: string
- name_last: string
- phone_number: string
- photo_url: string
- uid: string (Primary Key)
```
{
  "uid": "EXAMPLE_ID",
  "display_name": "Demo Demo",
  "email": "demo@gmail.com",
  "name_first": "Demo",
  "name_last": "Demo",
  "phone_number": "Phone number not set.",
  "photo_url": "",
  "is_homeowner": true,
  "is_verified": false,
  "contractor_birthday": "2025-11-09T19:00:00-05:00",
  "created_time": "2025-11-17T16:35:37-05:00"
}

```
## Jobs Collection (jobs)

## Purpose:
This collection stores job postings created within the ContraConnect application. Each document represents a single job listing that can be referenced by requests and contractors.

## Document ID:
job_id – Automatically generated unique identifier for the job.
Fields:
- job_id: string (Primary Key)
- title: string
- details: string
- starting_price: number
- type_of_work: array of strings
- created: timestamp

Document Structure:
```
{
  "job_id": "EXAMPLE_JOB_ID",
  "title": "Roofing",
  "details": "I can reshingle, repair, or give you a quote!",
  "starting_price": 350,
  "type_of_work": [
    "Roofing"
  ],
  "created": "2025-12-16T11:32:00-05:00"
}
```
## Requests Collection (requests)

## Purpose:
This collection stores job requests sent by homeowners to contractors within the ContraConnect application. Each document represents a proposed job engagement, including job details, pricing information, and acceptance status.

## Document ID:
request_id – Automatically generated unique identifier for the request.

## Fields:
- request_id: string (Primary Key)
- accepted: boolean
- contractor_ref: reference (Users document)
- homeowner_ref: string (Foreign Key, references Users.uid)
- homeowner_email: string
- job_ref: reference (Jobs document)
- req_title: string
- req_desc: string
- req_category: string
- req_price: number
```
{
  "request_id": "EXAMPLE_REQUEST_ID",
  "accepted": false,
  "contractor_ref": "/users/S0f4FKBazMSo8LlV7aU6aP5oWkL2",
  "homeowner_ref": "TdMMNQzsaAcVjuzFevcHq3PzeHA3",
  "homeowner_email": "hongo@gmail.com",
  "job_ref": "/jobs/hXm1e6U5uJy3cbVENw2m",
  "req_title": "Plumbing",
  "req_desc": "Plumber",
  "req_category": "false",
  "req_price": 0
}
```
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/aab13c0c-37cd-44df-a10c-86ea5c7a9927" />
