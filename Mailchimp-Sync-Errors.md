In case there is an error detected at the export time, the logs will display the error which is associated with it.

## **Invalid Email** 
Email address of the contact is not correct. It may contain special characters like ‘ , ; space etc. It also includes all well-known temporary email services like yopmail.com or sharklasers.com. <br>
**Sample Export Error** <br>
`bespoke1220@yopmail.com looks fake or invalid, please enter a real email address`

***
## Duplicate Email Address
If the subscriber's email already exists on the same Audience. <br>
**Sample Export Error** <br>
`random.arcadier@gmail.com is already a list member`

## Email is subscribed to multiple Audiences
If the subscriber has signed up to multiple audiences at the same time. <br>
**Sample Export Error** <br>
`"random@gmail.com has signed up to a lot of lists very recently; we're not allowing more signups for now`

## Blank Email Values
If no email is found in user's data <br>
**Sample Export Error** <br>
`This value should not be blank`

## Run time / Network /  Export Error
If the export has been interrupted or some other export error occurred in the background. <br>
**Sample Export Error** <br>
`The requested resource could not be found`

## Incomplete Export Data
This error occurs commonly if there are certain fields that are missing in the user's data.e.g (incomplete address)
**Sample Export Error** <br>
`Data did not match any of the schemas described in anyOf.`

## Forgotten / Deleted Email Not Subscribed
If the subscriber has been permanently deleted to Mailchimp. This email should be manually added to Mailchimp's Audience.If no intent to re-subscribe again, please **Archive the subscriber instead.** <br>
**Sample Export Error** <br>
 `"status_code": 400,`  <br>
        `"operation_id": null,` <br> 
        `"response": "{\"type\":\"http:\/\/developer.mailchimp.com\/documentation\/mailchimp\/guides\/error-glossary\/\",\"title\":\"Forgotten Email Not Subscribed\",\"status\":400,\"detail\":\"tashi@gmail.com was permanently deleted and cannot be re-imported. The contact must re-subscribe to get back on the list.\",\"instance\":\"\"}" `

