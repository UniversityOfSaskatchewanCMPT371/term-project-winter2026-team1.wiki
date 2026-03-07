# sEARCH CMS - Requirements Document

## R1. User interface requirements

R1.1. Should be desktop cross-platform (windows, macOS, Linux) first, mobile, would be a nice to have but not a priority

R1.2. Ability to register researchers by the system admin

R1.3. Ability to log into the application using the email and password the user chose

R1.4. Ability to request account access from the admin via the application

R1.5. Ability to access Archeological records

R1.6. Ability to search Archeological records

R1.7. Ability to use the system offline

## R2. Sign-up Specifications

R2.1. Require: email

R2.2. Require: Password with length specifications

R2.3. Require: System admin to create the account for the researcher

## R3. Log-in Specification (registered user)

R3.1. Require: email and password

## R4. Database specification

R4.1. Full schema: SQL schema design

R4.2. Database engine: Postgres Database engine

R4.3. Ability to store archetypes, units, dig sites & samples

## R5. sEARCH Specifications

R5.1. First page: Login screen asking for the email & password the system administrator used to create the researcher account

R5.2. Dashboard - Dashboard layout with left drawer containing all the sub menus present in the application

R5.3. Search feature: Different states:
- State 1: A search input put containing specified filters to search the archeological database
- State 2: Results of the search displayed underneath the search bar containing the returned records according to the search criteria and the applied filters if any

R5.4. Add Archeological records - Tab to add archeological records into the database

R5.5. Settings - Tab for the researcher to manage, change or update information on their account

## R6. Admin Interface requirements

R6.1. A dashboard separate from the researcher's view

R6.2. It should be desktop, cross-platform (MacOS, Windows, Linux)

R6.3. Has a view containing all the researchers in the system

R6.4. Selecting a researcher profile will bring up their information

R6.5. Ability to add new researcher accounts

R6.6. Ability to manage & update specific researcher account information
