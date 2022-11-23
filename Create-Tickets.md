**Ticket Module and Type creation**

As mentioned, you would need the **Manage Server** permission to create modules and types.


**Create Module**
* Create a new module with the command **/createmodule** which will display a input modal where you would need to fill in general information.
> **Module Title** is the title shown in your embedded message. This can later be edited.
When the module is created, a message will appear with a **ID** in the footer message. This is the module id of your server which will be used later to add types, edit the module and change different settings.

> **Module Message** is the message shown in the middle part of the embedded message where users want to open a ticket.

***

**Create Ticket Type**
* Create a new ticket type with the command **/createtype** which will ask for the modal-id as additional input to the command which is the ID displayed in the module footer.

> **Category ID**: This is the category where you want newly created tickets to appear. The bot will not set any permissions to the category. Leave it blank to let the bot create the category for you.

> **Button Label**: What should be displayed on the button your users want to click to open a new ticket. Emojis are supported.

> **Button Color**: You can choose between red, blue, grey and green as a color on the button.

> **Submit Message**: This is the message that will appear inside the embedded message in created ticket channel for the user.

> **Ticket Prefix**: When a new ticket channel is created, this will be the prefix followed by a id number. Ex: **ticket-139**

When submitted your module will update and add the ticket type.