### Functional description

On this page, User can log in to a personal account and get access to the own list of items.

### Mockup

The page consists of the header from the [main page](https://gitlab.com/Liovareg/rechi_front/wikis/Main-page) and authentification form.

##### Authentification form
![auth_form](/uploads/8ca451593d90e0e6f10b514346a9852e/auth_form.jpg)

###### Buttons

| Button | Description | Event | Label Key | Type |
|--------|------|-----------|-----|-------------|
|Submit|this button is used to check if the User's email and password are correct.|$ctrl.submit()|btn btn-default|submit|
||* if email and password are correct the user will be redirected to the list of items.|
|| * if email and password aren't correct (error 401) - the error message will show up on under the log In form.![error_msg](/uploads/c69e439d8e0c1d5ecfae8441ccf477c6/error_msg.jpg)|
|Cancel|this button is used to clear fields of email and password in the form|-|btn btn-default|reset value="Cancel"|




 
 