# Salesforce Recruitment & Employee Onboarding Management System

## Project Overview

This project is a complete Salesforce Admin implementation that automates the recruitment and employee onboarding process.

The system manages the entire candidate lifecycle, from application submission through interviews, offer approval, and employee onboarding.

The project demonstrates real-world Salesforce Administration concepts including custom objects, relationships, security, automation, approval processes, reports, and dashboards.

---

## Business Requirement

The HR department requires a centralized system to:

* Track candidate applications
* Manage interview rounds
* Generate and approve offers
* Convert selected candidates into employees
* Monitor onboarding progress
* Generate reports and dashboards
* Improve recruitment efficiency through automation

---

## Project Architecture

```text
Candidate
    |
    | Master-Detail
    |
Interview

Candidate
    |
    | Master-Detail
    |
Offer

Candidate
    |
    | Lookup
    |
Employee
    |
    | Lookup(User)
    |
Manager
```

---

## Objects Used

### Candidate

Stores applicant information.

Fields:

* Candidate Name
* Email
* Phone
* Experience
* Skills
* Status

Status Values:

* Applied
* Screening
* L1 Interview
* L2 Interview
* HR Round
* Selected
* Rejected
* Onboarded

---

### Interview

Stores interview details.

Fields:

* Interview Number
* Candidate
* Interview Date
* Interviewer
* Round
* Result

Rounds:

* L1
* L2
* HR

Results:

* Pass
* Fail
* Pending

---

### Offer

Stores offer details.

Fields:

* Offer Number
* Candidate
* Offer Date
* Salary
* Offer Status

Offer Status Values:

* Draft
* Submitted for Approval
* Approved
* Rejected
* Sent
* Accepted

---

### Employee

Stores employee information after onboarding.

Fields:

* Employee ID
* Candidate
* Joining Date
* Department
* Manager

---

## Salesforce Features Implemented

### Data Model

* Custom Objects
* Custom Fields
* Master-Detail Relationships
* Lookup Relationships

### User Interface

* Lightning App
* Page Layouts
* Dynamic Forms
* Path Configuration

### Business Logic

* Validation Rules
* Formula Fields
* Roll-Up Summary Fields
* Record Types

### Security

* Roles
* Role Hierarchy
* Permission Sets
* Sharing Rules
* Queue Management

### Automation

* Record Triggered Flows
* Email Alerts
* Approval Process

### Analytics

* Reports
* Dashboards

### Data Management

* Duplicate Rules
* Matching Rules
* Data Import Wizard
* Data Loader

---

## Security Model

### Roles

```text
CEO
 |
HR Manager
 |
Recruiter
 |
Interviewer
```

### Permission Sets

#### HR Access

* Create Candidate
* Read Candidate
* Edit Candidate

#### Interviewer Access

* Read Candidate
* Create Interview
* Edit Interview

#### Manager Access

* Approve Offers
* Read Offer Records

---

## Queue Management

### Candidate Screening Queue

Purpose:

All newly created candidates are automatically assigned to the Candidate Screening Queue.

Members:

* Recruiter 1
* Recruiter 2
* Recruiter 3

Benefits:

* Load balancing
* Shared ownership
* Improved visibility
* Faster candidate processing

---

## Validation Rules

### Experience Validation

Prevents users from entering negative experience values.

```text
Experience__c < 0
```

Error Message:

```text
Experience cannot be negative.
```

---

## Formula Fields

### Application Age

Calculates how many days have passed since the candidate application was created.

```text
TODAY() - DATEVALUE(CreatedDate)
```

---

## Roll-Up Summary Fields

Created on Candidate Object.

### Total Interviews

Counts related Interview records.

### Total Passed Interviews

Counts passed Interview records.

---

## Flow Automation

### Flow 1 - Candidate Status Automation

Trigger:

Interview record updated.

Logic:

```text
L1 Pass
 ↓
L2 Interview

L2 Pass
 ↓
HR Round

HR Pass
 ↓
Selected
```

Benefit:

Automatically updates Candidate Status.

---

### Flow 2 - Employee Creation

Trigger:

Offer Status = Accepted

Actions:

* Create Employee Record
* Update Candidate Status to Onboarded

Benefit:

Eliminates manual employee creation.

---

## Approval Process

### Offer Approval Process

Business Requirement:

Offers above ₹10,00,000 require manager approval.

Process:

```text
Offer Created
      ↓
Submit for Approval
      ↓
HR Manager
      ↓
Approve / Reject
```

Approval Actions:

* Update Offer Status to Approved
* Send Notification

Rejection Actions:

* Update Offer Status to Rejected

Benefits:

* Controlled salary approvals
* Audit trail
* Reduced manual follow-up

---

## Reports

### Candidates by Status

Shows recruitment pipeline.

### Interview Success Rate

Measures interview effectiveness.

### Offers Accepted

Tracks offer conversion.

### Department Wise Employees

Shows workforce distribution.

---

## Dashboard

### Recruitment Dashboard

Components:

* Total Candidates
* Total Interviews
* Offers Sent
* Offers Accepted
* Candidate Pipeline
* Hiring Trends
* Interview Results

Benefits:

Provides management visibility into recruitment performance.

---

## Project Workflow

```text
Candidate Application
        ↓
Candidate Created
        ↓
Assigned to Queue
        ↓
Screening
        ↓
L1 Interview
        ↓
L2 Interview
        ↓
HR Interview
        ↓
Selected
        ↓
Offer Creation
        ↓
Manager Approval
        ↓
Offer Sent
        ↓
Offer Accepted
        ↓
Employee Created
        ↓
Onboarded
```

---

## Screenshots

### Candidate Object

Add screenshot here.

### Interview Object

Add screenshot here.

### Flow Automation

Add screenshot here.

### Approval Process

Add screenshot here.

### Recruitment Dashboard

Add screenshot here.

---

## Learning Outcomes

This project demonstrates:

* Salesforce Data Modeling
* Security Implementation
* Business Process Automation
* Approval Management
* Reporting and Analytics
* User Access Management
* End-to-End Recruitment Lifecycle Management

---

## Future Enhancements

* Experience Cloud Candidate Portal
* Resume Upload Management
* AI Candidate Scoring
* Integration with Job Portals
* Automated Offer Letter Generation
* Employee Asset Management

---

## Author

Salesforce Admin Project

Recruitment & Employee Onboarding Management System
