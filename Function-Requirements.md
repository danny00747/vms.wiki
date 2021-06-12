
## US 1: Account creation

<details>
  <summary>Details</summary>
  
  ### Description 

As a visitor I would like to create an account in order to access the proposed services.

  ### Prerequisites 

No prerequisite for this user story apart from technology stack to be used.

  ### Detailed description

##### Frontend - Angular

-   Implement a home page that will be displayed when you connect to the site.

-   Implement on the homepage a button on the top right corner. The latter should have  _"register"_ as it's label.

-   Implement a registration page with a registration form.

-   When the submit button is clicked, two inputs should be displayed. One to contain the key that was sent by email and 
    the second code that was sent to the user'phone number. 

##### Technical Task : registration form

<h3 align="center">
    <a>
    <img src="https://user-images.githubusercontent.com/35780000/121757233-2fb7d900-cb1d-11eb-9f84-86cbc561ecca.png" width="670" height="400" alt="">
    </a>
</h3>

The form must consist of the following:

1.  username text field : 

    -   The label should be *username*

    -   The text field is limited to 32 characters max & 4 characters min.
    
    -   This a required field.

2.  email field : 

    -   The label should be *email*

    -   The text field is limited to 128 characters max & 4 characters min.

    -   Check the validity of the e-mail: presence of an "@" in the e-mail and of a "." after the "@".

    -   Just after the text field must be either an image of a red cross (e-mail is not valid) or a green V (e-mail is valid).

        *   e-mail is not valid
            <h3 align="left">
              <a>
              <img src="https://user-images.githubusercontent.com/35780000/121757987-e026dc80-cb1f-11eb-93e4-968dea127baf.png" width="490" height="95" alt="">
              </a>
            </h3>
                
        *   e-mail is valid
            <h3 align="left">
              <a>
              <img src="https://user-images.githubusercontent.com/35780000/121758023-ffbe0500-cb1f-11eb-8d4b-2a4e60ab358a.png" width="490" height="85" alt="">
              </a>
            </h3>
    
    -   This a required field.

3.  password text field : 

    -   The label should be *password*

    -   The text field is limited to 255 characters max & 4 characters min.
    
    -   This a required field.

4.  phone number field : 

    -   The label should be *phone number*

    -   The text field is limited to 12 numbers max & 10 numbers min.
    
    -   This a required field.

5.  road text field : 

    -   The label should be *road*

    -   The text field is limited to 128 characters max.
    
    -   This a required field.

6.  house number field : 

    -   The label should be *house number*
    
    -   This a required field.

7.  post code field : 

    -   The label should be *post code*
    
    -   This a required field.

8.  town name : 

    -   The label should be *town name*

    -   The text field is limited to 128 characters max.
    
    -   This a required field.

9.  Register button is only active:


    -  If all required fields are filled in and valid. Upon a successful registration a message should be displayed.
        
       <h3 align="left">
        <a>
         <img src="https://user-images.githubusercontent.com/35780000/121759226-f4b9a380-cb24-11eb-9afd-ae51c8817b61.gif" width="670" height="400" 
         alt="">
       </a>
      </h3>

10. Register button is only inactive:


    -  If one required field is not filled in or invalid.
       <h3 align="left">
        <a>
         <img src="https://user-images.githubusercontent.com/35780000/121759416-db652700-cb25-11eb-946b-e88ec98caec9.png" width="670" height="400" 
         alt="">
       </a>
      </h3>

---

##### Technical Task : Backend API - JAVA Spring

-   **api/v1/register** : POST query. with the following `JSON` body 
    avec les champs suivant :
    
    ```json
    {
        "username": "john123",
        "userEmail":"john123@gmail.com",
        "password":"dsbQwxAez&é§/ms",
        "phoneNumber": "+32481713520",
        "addressDTO": {
            "road": "rue de la place",
            "postBox": 3,
            "houseNumber": 12,
            "townDTO": {
                 "postcode": "1300",
                 "name": "Wavre"
            }
        }
    }
    ```
    
    *   If all goes well, the server sends an HTTP 201 code with the following response body :  
        
        <h3 align="left">
          <a>
            <img src="https://user-images.githubusercontent.com/35780000/121760422-f25a4800-cb2a-11eb-86c5-f2a4027d6cef.png" width="670" height="400" 
             alt="">
          </a>
        </h3>

    
    *   If the user already exists, the server sends an HTTP 409 code with the following response body :

        <h3 align="left">
          <a>
            <img src="https://user-images.githubusercontent.com/35780000/121760813-f8512880-cb2c-11eb-9266-5ab9190aff54.png" width="670" height="400" 
             alt="">
          </a>
        </h3>


    *   If one or more required fields sent are invalid/missing, the server 
        sends an HTTP 404 code with a list all error(s) in the response body :

        <h3 align="left">
          <a>
            <img src="https://user-images.githubusercontent.com/35780000/121761237-ea9ca280-cb2e-11eb-85a5-35cc85e6333a.gif" width="750" height="480" 
             alt="">
          </a>
        </h3>


##### Technical Task : Database (PostgreSQL)

-   Set up a postgres database for this application

-   Create `users` table containing the following columns : 

    1.  `id` : [uuidv4](https://www.postgresql.org/docs/9.4/uuid-ossp.html "uuidv4"), auto generated, primary key

    2.  `username` : varchar(32) unique

    3.  `email` : varchar(255)

    4.  `phone_number` : varchar(15)
    
    5.  `password` : varchar(15) hashed by [bcrypt](https://www.npmjs.com/package/bcrypt "bcrypt")

    6.  `activated` : boolean default false 

-   Create `town` table containing the following columns : 

    1.  `postcode` : integer, primary key

    2.  `name` : varchar(128) unique

-   Create `address` table containing the following columns : 

    1.  `id` : [uuidv4](https://www.postgresql.org/docs/9.4/uuid-ossp.html "uuidv4"), auto generated, primary key

    2.  `road` : varchar(50) 

    3.  `post_box` : integer

    4.  `phone_number` : integer
    
    5.  `house_number` : integer

    6.  `user_id` : a foreign key pointing the `users` table
    
    7.  `postcode` : a foreign key pointing the `town` table


----

### Expected behavior

The user will fill in all the required fields of the registration form and the 
"Register" button will be activated so that he can create an account.

If one or more fields in the form are incorrect, an error message is displayed on the field containing the error. 

If the chosen username or email is already present in our database, an error message is displayed. 

A user should be able to verify thier email through a secret key.

A user should be able to verify thier phone number through a verification code sent to thier phone.

A user should be redirected to the login page upon a successful registration. 

None active users should not able to log in to thier account 

---

### User story validation

- As a visitor to the site, I would like to create an account in order to access provided services
 
---

</details>

---

## US 2: Authentication

> As a user I would like to log in to access my account.

---

## US 3: Edit profile

> As a user I would like to have access to my personal data so that I can view and modify them if necessary.

---

## US 4: Homepage

> As a visitor I would like to have a homepage to have more information about provided services.

---

## US 5: Navigation

> As a user I would like to be able to navigate between the different features/pages of the site so that I can easily consult them.

---

## US 6: Cars preview

> As a user I would like to see all cars up for rent so that I can choose which one to book.

---

## US 7: Car details

> As a user I would like to see all information about one specific car so that I can see if it meets my requirements or not.

---

## US 8: Contact page 

> As a visitor I would like to see all information about how get in contact with the company so that I can contact if necessary.

---

## US 9: About page 

> As a visitor I would like to see all information about the company background, main services, policies so that I can trust everything is legit.

---

## US 10: FAQ page 

> As a visitor I would like to see an FAQ page so that I can learn more about the company and how it operates. 

---

## US 11: Filtered car search 

> As a visitor I would like to search a car based on different filters so that I can only see cars that meet my requirements. 

---

## US 12: Car search based on pickup date & return date

> As a visitor I would like to search a car based on these filters so that I can only see all available cars between those dates. 

---

## US 13: Car search based on it's brand

> As a visitor I would like to search a car based it's brand so that I can only see all available cars of the chosen brand. 

---

## US 14: Car search based on it's pricing class (premium - standard - basic)

> As a visitor I would like to search a car based it's pricing class so that I can only see cars that i can afford. 

---

## US 15: Car search based on it's cost per day

> As a visitor I would like to search a car based it's cost per day class so that I can only see cars that i can afford. 

---

## US 16: Reservation summary 

> As a user I would like a reservation summary upon a successful reservation so that I can see all i need to know about this reservation. 

---

## US 17: Reservation cancellation

> As a user I would like a cancel a reservation if necessary so that it can be booked by others. 
---

## US 18: Rent Terms 

> As a visitor I would like to see all rental terms so that I'm aware of what i'm getting into before booking a car.
---

## US 19: Booking calendar 

> As an admin I would like see to a calendar containing all reservations in the database so that I can easily manage them.
---

## US 20: View a reservation details through calendar

> As an admin I would like see to click on a certain reservation found in a calendar so that I can learn more about it therefore manage it.
---

## US 21: Colour coded calendar reservations

> As an admin I would like see to different colors on reservations found in a calendar based on thier current state so that I can easily pick out which are cancelled for instance.
---

## US 22: List all users

> As an admin I would like see to a list of all users found in the databse so that i can easily manage them.
---

## US 23: Edit any user

> As an admin I would like have access to edit any user information so that i have full control of what's displayed on the website.
---

## US 24: Cancel any user reservation 

> As an admin I would like have access to cancel any user's reservation in case they are unable or forgot to so that i have full control of all rented cars.
---

## US 25: View any user reservation 

> As an admin I would like have access to view any user's reservation so that i can make sure everything is order and to keep track of everyone's reservation. 
---

## US 26: Filtered user search based on thier reservation state

> As an admin I would like have access to search all users that cancelled thier reservation so that i can make sure that every single one of them is order. 
---

## US 27: Filtered user search based on thier username

> As an admin I would like have access to search a users by thier username so that i can easily find them in case there is a problem.  
---

## US 28: Filtered user search based on thier active status

> As an admin I would like have access to search a users by thier active status so that i can easily find all inactive users at once for instance. 
---

## US 29: Bulk delete users 

> As an admin I would like have access to bulk delete users so that i can easily delete all inactive users for instance. 
---

## US 30: Export all or selected users reservation in a PDF file 

> As an admin I would like export all or some users reservation info in a pdf file so that i can easily print it for instance and stored it somewhere safe or send it to accountants. 

## US 31: Export all or selected users reservation in a Excel file 

> As an admin I would like export all or some users reservation info in an Excel file so that i can easily make some data manipulation such as calculating the total income for the month of july. 
---

## US 32: List all cars 

> As an admin I would like to have access to view all cars found in the database  so that i can easily manage them. 
---

## US 33: Edit a car information

> As an admin I would like to have access to edit a specific car information so that users have up date information regarding every car in the system. 
---

## US 34: Sorted list of all cars by price 

> As an admin I would like to sort all cars found in the database by price so that i can easily manage them. 
---

## US 35: Filtered list of all cars by thier pricing class 

> As an admin I would like to filter all cars based on thier pricing class so that i can easily manage a specific class at a time. 
---

## US 36: PickList of all damaged cars 

> As an admin I would like to drag and drop some or a specific to a bucket of damaged cars so that i can easily manage cars that are up for repair. 
---

## US 37: Make available repaired cars

> As an admin I would like to drag and drop some or a specific repaired car to a bucket of available cars so that users can book it again. 
---

## US 38: Reset password 

> As a user I would like to reset my password so that i can change my password if forgotten. 
---

