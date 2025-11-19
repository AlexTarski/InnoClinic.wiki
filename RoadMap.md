> [!NOTE]
> In our project, SPAs are developed in parallel with APIs. Therefore, every implemented API feature is also relevant for the SPA.

# Features

## Authorization API
:white_check_mark: Sign up<br>
:white_check_mark: Sign in<br>
:white_check_mark: Sign out<br>
:white_check_mark: Sign in as a worker<br>
:white_check_mark: Sign out as a worker<br>

## Offices API
:white_check_mark: View offices<br>
:white_check_mark: View office information<br>
:white_check_mark: Create office<br>
:white_check_mark: Change office's status<br>
:white_check_mark: Edit office<br>

## Documents API
:white_check_mark: Photos storage<br>

## Implement Profiles API
:white_check_mark: View doctors (as Patient)<br>
:white_check_mark: View doctors (as Admin)<br>

## Implement Services API
:white_check_mark: View services (as Patient)<br>

# Plans
## Implement Profiles API
- Create patient’s profile
- Create doctor’s profile
- View patient’s profile by patient
- View patient’s profile by doctor
- View doctor information
- View doctor’s profile by doctor
- Edit doctor’s profile
- Filter doctor list by specialization
- Change doctor's status
- Filter doctor list by office
- Filter doctor list by office (admin)
- Filter doctor list by office (receptionist)
- Filter doctor list by specialization (admin)
- Search doctor by name
- Search doctor by name (admin)
- View doctor’s profile (admin)
- Create patient’s profile (admin)
- Delete patient’s profile
- Edit patient’s profile
- Search patient by name (admin)
- View patient’s profile (admin)
- View patients (admin)
- Create receptionist’s profile
- Delete receptionist’s profile
- Edit receptionist’s profile
- View receptionist’s profile
- View receptionists

## Implement Services API
- Create specialization
- Change specialization’s status
- Edit specialization
- View specialization’s info
- View specializations list
- Create service
- Change service’s status
- Edit service
- View service’s info

## Add logic to Services API to publish messages to RabbitMQ

## Implement Appointments API
- Create an appointment
- View appointment schedule by doctor
- View appointment list by receptionist
- Approve appointment
- Cancel appointment
- View appointment history by doctor
- View appointment history by patient
- Create appointment result
- Edit result information
- View appointment result by doctor
- View appointment result by patient
- Download appointment result

## Implement Time Slots Generator
- Select Date and Time Slot

## Implement Documents API
- Implement for documents

## Implement Notifications Service
- Get notification about appointment on email
- Get appointment result on email

## Infrastructure & Enhancements
- Switch RabbitMQ to Service Bus for non local development
- Switch hosted services as local consumers to Azure Functions

## Implement Gateway API

## Implement caching