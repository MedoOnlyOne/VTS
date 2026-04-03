# VACATION TRACKING SYSTEM

## 1. Vision
A Vacation Tracking System (VTS) will provide individual employees with the
capability to manage their own vacation time, sick leave, and personal time off,
without having to be an expert in company policy or the local facility’s leave
policies.

- give individual employees the capability and responsibility to manage this particular aspect of their employment
  agreements with the company.
- the need to streamline the functions of the human resources (HR) department, to
  minimize noncore, business-related activities of management, and to give a sense
  of empowerment to the employees.

## 2. Function requirements
- Validating and verifying leave time requests.
- Enables manager approval.
-  Provides access to requests for the previous calendar year.
- Allows requests to be made up to a year and a half in the future.
- Uses e-mail notification to request manager approval and notify employees of request status changes.
-  Enables the HR and system administration personnel to override all actions restricted by rules, with logging of those overrides.
-  Allows managers to directly award personal leave time.
- Provides a Web service interface for other internal systems to query any given employee’s vacation request summary.
- Interfaces with the HR department legacy systems to retrieve required employee information and changes

## 3. Non-function requirements
- The system must be easy to use.
- Implements a flexible rules-based system.
- Keeps activity logs for all transactions.

## 4. Constraints
- Uses existing hardware and middleware.
- Is implemented as an extension to the existing intranet portal system.
- Uses the portal’s single-sign-on mechanisms for all authentication.

## 5. Domain
- Enable employees to submit a vacation request which is matching the company's compliance
- Vacation requests may require manager approval
- HR can view and manage all employees' records

## 6. Actors list
| Actor        | Rule                                                                                                                                                                                                            |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Employee     | Manage his vacation time                                                                                                                                                                                        |
| Manager      | An employee, with the added responsibility of approving vacation requests for immediate subordinates.                                                                                                           |
| Clerk        | A member of the HR department who can view employees’ personal data and is responsible for ensuring that employees’ information in all HR systems is up to date, add or remove nearly any record in the system. |
| System Admin | Responsible for the smooth running of the system’s technical resources and for collecting and archiving all log files.                                                                                          |

## 7. Entity Diagram
<img src="./Entity diagram.png">

## 8. Flow chart
### 8.1 Employee flow chart
<img src="./Employee flow chart.png">

### 8.2 Manager flow chart
<img src="./Manager flow chart.png">

## 9. Sequence diagram
### 9.1 Employee sequence diagram
<img src="./Employee sequence diagram.png">

### 9.2 Manager sequence diagram
<img src="./Manager sequence diagram.png">

## 10. Pseudocode
### 10.1 Employee pseudocode
```
CreateVacationReq(vacation_req):
  emp_login()
  data = fetch_emp_data()
  if(validate(vacation_request)):
    if(vacation_request.needs_approval()):
      notify(vacation_request.manager)
    show_home_page()
  else:
    show_create_vacation_page_with_error()
```
### 10.2 Manager pseudocode
```
ApproveOrReject(vacation_req):
  mng_login()
  data = fetch_mng_data()
  action(vacation_req)
  notify(vacation_req.employee)
```