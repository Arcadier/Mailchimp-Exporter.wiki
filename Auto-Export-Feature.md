If the Mailchimp plugin is **ON**, all users who will sign up on the Marketplace will automatically be exported on the registered Mailchimp account.

***
Update subscriber's details automatically once the user modified their Profile settings.

**PUT / PATCH** `https://<dc>.api.mailchimp.com/3.0/lists/<listId>/members/<memberId>` <br>
* **memberId** - The MD5 hash of subscriber's email address. <br>
* **listId** -  the Audience ID of the subscriber /user.

<img src="https://i.ibb.co/gjy0KXv/Screenshot-99.png" alt="Screenshot-99" border="0">

***

<img src="https://i.ibb.co/QNgv1ZP/Screenshot-98.png" alt="Screenshot-98" border="0">