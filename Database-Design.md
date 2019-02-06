This is the preliminary design to the job application tracking microservice.

It is subject to change during the implementation phase.

# Tables

* Applications
* Inhouse
* External
* Season

# Attributes

## Applications
* `application_id` : integer, primary key, unique, mandatory
* `date` : date, mandatory
* `user_id`: integer, mandatory, comes from auth microservice
* `inhouse` : Boolean, true if it's an inhouse posting false if not
* `season` : foreign key Season table
* `status` : String, tracks the status of a given application. Can be modified by user for external postings but not for inhouse postings.

## Inhouse
* `unique_id` : primary key
* `application_id` : foreign key from `Applications`
* `job_id` : integer, mandatory, comes from inhouse postings microservice
* `resume` : String, mandatory, location on disk
* `comments` : String, optional

## External
* `unique_id`: primary key
* `application_id` : foreign key from `Applications`
* `job_url`: String, mandatory
* `job_title`: String

## Season
* `unique_id` : primary key
* `name`: String, unique, mandatory