### Functional description

On this panel, User can add a new item to the list of items with name, description and picture.

### Mockup

##### Add item  button
![addItem_btn](/uploads/96b3cd89481e21db460c3f540c6f5943/addItem_btn.jpg)

| Button | Description | Event | Label Key | Type |
|--------|-------------|-------|-----------|------|
| AddItem | this button is used to show Add Item form. The button is hidden when the panel is shown and vice versa. | ng-click="showpanel=true" ng-hide="showpanel" | btn btn-default + glyphicon glyphicon-plus |button |


The form for adding item 
![add_item_panel](/uploads/1230ad1cd100d26ce97ee188b25fbb65/add_item_panel.jpg)

##### Inputs

|Input|Model|
|-----|-----|
|item name|$ctrl.newItem.name|
|item description|$ctrl.newItem.description|

##### Buttons

| Button | Description | Event | Label Key | Type |
|--------|-------------|-------|-----------|------|
| Select | this button is used to select the picture for the item | ngf-select ng-model="$ctrl.newImage" | btn btn-default | |
| Add|this button is used to add new element to the list|$ctrl.saveItem()| btn btn-default |submit|
| Cancel | this button is used to clear fields of the form | - | btn btn-default | reset value="Cancel" |

**Preview** of pre-loaded picture:

* picture: width = "60" ngf-thumbnail="$ctrl.newImage"
* picture's title: {{$ctrl.newImage.name}}

 


