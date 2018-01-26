### Functional description

On this page, User can register a personal account.

### Mockup

The page consists of the header from the [main page](https://gitlab.com/Liovareg/rechi_front/wikis/Main-page) and registration form.

##### Registration form
![reg_form](/uploads/60b9573932a3b676b8f3dd3913831da4/reg_form.jpg)

###### Buttons

| Button | Description | Event | Label Key | Type |
|--------|-------------|-------|-----------|------|
| Submit | this button is used to register new user| $ctrl.saveNewUser()| btn btn-default | submit |
| Cancel | this button is used to clear fields of email, password and name in the form | - | btn btn-default | reset value="Cancel" |