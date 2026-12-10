# Risk-assessment
EXPERIMENT 5: Auditing Cloud Activity Using AWS CloudTrail
Objective
To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

Requirements
AWS Account
Web Browser
Internet Connection
Amazon S3 Access
AWS CloudTrail
PART A — ACCESS AWS CLOUDTRAIL
Step 1: Login to AWS
Open the AWS Management Console.
Sign in using your AWS account.
In the AWS search bar, type CloudTrail.
Select AWS CloudTrail.
Screenshot 1: AWS CloudTrail Dashboard
<img width="567" height="320" alt="image" src="https://github.com/user-attachments/assets/4756eca9-4d94-4914-8f52-cc80d8d2527f" />
Step 2: Open Event History
In the CloudTrail navigation menu, select Event history.
CloudTrail displays recent AWS activity.
Review the available events.
The Event History page may display the following information:

Event Time
Username
Event Name
Event Source
Resource Type
Resource Name
Screenshot 2: CloudTrail Event History
<img width="572" height="320" alt="image" src="https://github.com/user-attachments/assets/145babb6-efb8-4b9a-ab7e-62231ccace3b" />
PART B — ANALYZE A CLOUDTRAIL EVENT
Step 3: Select an Event
From the Event History list, select an S3-related event.
Click the event to open its details.
Examine the event information and event record (JSON).
For this experiment, a CreateBucket event can be used.
Step 4: Analyze the CreateBucket Event
The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.

Observation Table 1: CreateBucket Event
<img width="578" height="625" alt="image" src="https://github.com/user-attachments/assets/62c4a600-3fbd-4bef-80e2-a6879055b8f8" />
<img width="598" height="367" alt="image" src="https://github.com/user-attachments/assets/b12958fa-268d-4974-bd68-5b428e31c0de" />


PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT
Step 5: Select Another Event
Return to CloudTrail → Event history.
Select another event.
Open its details.
Record the important fields.
For example, an event such as AuthorizeSecurityGroupIngress may be present.

This event is associated with Amazon EC2.

Step 6: Analyze the Second Event
Observation Table 2: AuthorizeSecurityGroupIngress Event
<img width="570" height="317" alt="image" src="https://github.com/user-attachments/assets/4889f1a3-3119-4fb3-ae82-b0cfe36dfba5" />
PART E — SECURITY AUDIT ANALYSIS
Step 8: Identify Who, What, When and Where
For each event, identify the following:

WHO?

Who or which identity performed or generated the activity?

WHAT?

What AWS operation was performed?

WHEN?

At what date and time did the activity occur?

WHERE?

In which AWS Region did the activity occur?

RESULT?

Was the operation successful or did it generate an error?

Step 9: Prepare the Final Audit Table
<img width="538" height="227" alt="image" src="https://github.com/user-attachments/assets/2b1d8987-eaef-476c-a7ca-c7845cc448a1" />
PART F — SCREENSHOTS TO SUBMIT
Students should capture and submit the following screenshots:

 AWS CloudTrail Dashboard
 CloudTrail Event History
 CreateBucket Event Details
 Second CloudTrail Event Details
 Final Audit/Observation Table
 RESULT
The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status.

The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
