This is the preliminary design to the job application tracking microservice.

It is subject to change during the implementation phase.

# Tables

* Applications
* Inhouse
* External

# Columns

## Applications
* `application_id` : integer, primary key, unique, mandatory
* `date` : date, mandatory
* `user_id`: integer, mandatory, comes from auth microservice
* `inhouse` : Boolean, true if it's an inhouse posting false if not
* `status` : String, tracks the status of a given application. Can be modified by user for external postings but not for inhouse postings.
* `resume`: String

## Inhouse
* `unique_id` : primary key
* `application_id` : foreign key from `Applications`
* `job_id` : integer, mandatory, comes from inhouse postings microservice

## External
* `unique_id`: primary key
* `application_id` : foreign key from `Applications`
* `url`: String, mandatory
* `position`: String
* `company`: String
* `date_posted`: Datetime
* `deadline`: Datetime