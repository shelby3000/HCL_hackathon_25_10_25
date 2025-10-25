# HCL_hackathon_25_10_25

Smart bank - Modular Banking Backend System
Tech Stack- Python, Django, MySql
project name - smart_bank_app_main

1.python ,django installation

2.created virtual environment

3.core dependencies(drf)
rest_framework

4.environment variables
settings.py INSTALLED_APPS include apps

5.created Database models
    #user_management_app->models->
    -user(email,fname,lname,is_cust,is_admin),
    -kyc(extends user doctype,docid,status,sub_date)
    #accounts_app->models->
    -account(customer,acc_num,type,balance,isactive,date_opened)

6.built api endpoints
authentication
POST /api/v1/register/

usermanage kyc
GET /api/v1/profile/
POST /api/v1/kyc/submit/
GET /api/v1/kyc/status/

acc management
POST /api/v1/accounts/
GET /api/v1/accounts/
GET /api/v1/accounts/<acc-number>/

Transactions
POST /api/v1/transactions/deposit/
POST /api/v1/transactions/withdraw/
POST /api/v1/transactions/transfer/
GET /api/v1/transactions/history/





Use Case: User Registration and KYC
1.API Endpoint: A POST endpoint will receive customer details (name, email, phone, password).
2.Validation: The system checks if the email is already registered. If not, a new User instance is created with is_customer=True.
3.Profile Creation: A corresponding KYC record is created, initially with status='PENDING'.
4.Admin Review: An admin can later review the KYC details through the Django admin interface and update the status to APPROVED. An API endpoint could also be provided for this purpose.
