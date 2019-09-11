With this plugin, we will only get List / Audience of the subscriber's Mailchimp account. <br>

**# List / Audience API access:** [Mailchimp Lists](https://developer.mailchimp.com/documentation/mailchimp/reference/lists/#%20)
<br> 
**Authorization:** API key <br>
Get information about all lists
GET `https://<dc>.api.mailchimp.com/3.0/lists/'`  <br>
Get information about all lists
GET`'https://<dc>.api.mailchimp.com/3.0/lists/{list_id}`  <br>

Once we are able to retrieve the List details, we will need to get the List/Audience ID to be saved in our custom fields.<br>
**Sample Code for Free Accounts**  <br>

`use \DrewM\MailChimp\MailChimp;` <br>
`$mailchimp_account = $MailChimp->get("/", $clientSecret);` <br>
`$account_type =  json_encode($mailchimp_account['pricing_plan_type']);` <br>
`$account_type =  str_replace('"', '', $account_type);` <br>
    `if ($account_type == 'forever_free') {` <br>
        `$mailchimp_list = $MailChimp->get("lists", $clientSecret); ` <br>
            `foreach($mailchimp_list['lists'] as $lists) { ` <br>
                    `$name = $lists['name']; ` <br>
                    `$audience_id = $lists['id']; `<br>
                 }


