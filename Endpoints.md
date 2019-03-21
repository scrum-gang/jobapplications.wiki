# General

## Deployment
The API can be found here: https://scrum-gang-job-applications.herokuapp.com/

## Headers
- `Content-Type`: `application/json`
- `Authorization`: `<auth_token>`

# Applications
## View
- `GET` to `/applications/user/<user_id>` to view by `USER ID`
- `GET` to `/applications/user/<user_id>/<application_type>` to view by `USER ID` and `APPLICATION TYPE` ("internal" or "external")
- `GET` to `/applications/job/<job_id>` to view by `JOB ID`
- `GET` to `/applications/<application_id>` to view by `APPLICATION ID`

# Inhouse Applications
## Apply
`POST` to `/apply/internal/`:
- `user_id`: ID of the user applying
- `job_id`: ID of the job the user is applying to
- `resume`: Handy tool for applying to jobs

## Update
`PUT` to `/update-status/internal`:
- `id`: Job application ID
- `new_status`: New status of the job application

## Withdraw
`DELETE` to `/withdraw/internal`:
- `id`: Job application ID

# External Applications
## Apply
### `POST` to `/apply/external`
#### Body
- `url`: URL of the external posting
- `position`: Job position of the external posting
- `company`: Company where job takes place
- `resume`: Handy tool for applying to jobs
- `date_posted`: When the application was posted
- `deadline`: Deadline to apply for the job
- `user_id`: ID of the user applying

#### Sample Response
```
[
    {
        "date": "2019-03-21 11:58:47.526299",
        "id": 71,
        "is_inhouse_posting": false,
        "resume": "",
        "status": "Applied",
        "user_id": "potato"
    }
]
```

## Update
### `PUT` to `update-status/external`
#### Body
- `id`: Job application ID
- `new_status`: New status of the job application
#### Sample Response
```
[
    {
        "date": "2019-03-21 11:58:47.526299",
        "id": 71,
        "is_inhouse_posting": false,
        "resume": "",
        "status": "asdasdasd",
        "user_id": "potato"
    }
]
```

## Withdraw
### `DELETE` to `/withdraw/external`
#### Body
- `id`: Job application ID

#### Sample Response
```
{
    "status": "success"
}
```

# Interview Questions
## Create
`POST` to `/interview/question`:
- `application_id`: ID of the application to which the question maps to
- `question`: Interview question
- `auth`: Authentication token

## Update
`PUT` to `/update/question`:
- `id`: Question ID
- `new_question`: New question for that interview

## View
`GET` to `/interview/question/<application_id>`