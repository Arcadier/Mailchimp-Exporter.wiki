A GET call to the URL returned in the batch resources **response_body_url** returns a gzipped tar archive of JSON files that contain the results of operations in the following format: [More information on Batch Operation](https://developer.mailchimp.com/documentation/mailchimp/guides/how-to-use-batch-operations/) <br>
`[` <br>
    `{` <br>
        `"status_code": 200,` <br>
        `"operation_id": "my-id",` <br>
        `"response": "{...}"` <br>
    `},...` <br>
`]` <br>

After a successful export, a gzipped tar archive (json files) holds the results of the exported data. Plugin automatically downloads this file and take care of the json responses.

This function performs the whole operation of managing the response which will be displayed on admin dashboard. <br>
`function processUserData($clientSecret,$batch_id,$userType,$dir){` <br>
    `getTarFile($batch_id,$clientSecret,$userType,$dir);` <br>
    `getJSONFile($batch_id,$dir); ` <br>
    `extractJSONData($batch_id,$dir); ` <br>
    `getData($batch_id,$dir);` <br>
    `setUserToData($batch_id, $dir, $userType); //added function to modify the json data` <br>
    `error_log('successfully processed the ' .$userType . ' data');`<br>
`}`<br>

