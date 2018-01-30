### Functional description
On this page, User can SignIn and SignUp to a personal account and get access to the list of items.

### Mockup

##### The main page consists of the Navigation panel, SignIn and SignUp forms. 

* #### *Navigation Panel* with Logo and block of buttons
![](http://res.cloudinary.com/tania/image/upload/c_scale,w_829/v1517343863/Nav_pan_equkvh.jpg)

##### Block of buttons
|Button|Icon|Event|Label|
|------|----|---------|---|
|LogOut|![logOut_button](http://res.cloudinary.com/tania/image/upload/v1517343776/LogOut_btn_in2ipy.jpg)|LogOut|LOGOUT_btn|
|EN|![EN](http://res.cloudinary.com/tania/image/upload/v1517344174/EN_btn_vrexto.jpg)|change language to english|-|
|UA|![UA](http://res.cloudinary.com/tania/image/upload/v1517344174/UA_btn_a5plqy.jpg)|change language to ukrainian|-|

##### Logo picture:
you could find image of logo [here]("")


* #### *SignIn form*

###### Functional description
User can log in to a personal account and get access to the own list of items by using this form

###### Mockup
![auth_form](http://res.cloudinary.com/tania/image/upload/c_scale,w_183/v1517344938/auth_form_shvv9z.jpg)

###### Buttons

| Button  | Event | Label Key |
|--------|-----------|-----|
|Submit|this button is used to check if the User's email and password are correct.|LOGIN_btn|
||* if email and password are correct the user will be redirected to the list of items.|
|| * if email and password aren't correct (error 401) - the error message will show up on under the LogIn form|
|SignUp|this button is used to open SignUp panel|SIGNUP_btn|

* #### *SignUp form*

###### Functional description
User can register a personal account by using this form

###### Mockup
![auth_form](http://res.cloudinary.com/tania/image/upload/c_scale,w_183/v1517344938/reg_form_fkowfg.jpg)

###### Buttons

| Button  | Event | Label Key |
|--------|-----------|-----|
|Submit|this button is used to register new user|SUBMIT_btn|
|LogIn|this button is used to open SignIn panel|LOGIN_btn|

###### Inputs
name: User's name
email: User's email
password: User's password