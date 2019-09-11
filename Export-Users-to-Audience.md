Manually export Marketplace users to Mailchimp List / Audience. <br>
&nbsp; &nbsp;&nbsp; <img src="https://i.ibb.co/h9PzzcQ/Screenshot-65.png" alt="Screenshot-65" border="0"> <br>

1. Query for the current users in the marketplace <br>
   `$url = $baseUrl . '/api/v2/admins/'. $userId . '/users?role=user&ignoreGuest=true&pageSize=100'; ` <br>
   `$result = callAPI("GET", $admin_token['access_token'], $url, false);` <br>
2. Query for the each user's address <br>
   `$url = $baseUrl . '/api/v2/users/' . $userId .'/addresses';` <br>
   `$useraddressinfo = callAPI("GET", $admin_token['access_token'], $url, false);` <br>
3. Export each user to Audience. <br>
   <img src="https://i.ibb.co/gVp7kGq/Screenshot-66.png" alt="Screenshot-66" border="0">

**Batch Subscribe** <br>
`function batchSubscribe(array $data, $apikey)` <br>
`{` <br>
    `$auth          = base64_encode('user:' . $apikey);` <br>
    `$json_postData = json_encode($data,true);` <br>
    `$ch            = curl_init();` <br>
    `$dataCenter    = substr($apikey, strpos($apikey, '-') + 1);` <br>
    `$curlopt_url   = 'https://' . $dataCenter . '.api.mailchimp.com/3.0/batches/';` <br>
    `curl_setopt($ch, CURLOPT_URL, $curlopt_url);`<br>
    `curl_setopt($ch, CURLOPT_HTTPHEADER, array('Content-Type: application/json',`<br>
        `'Authorization: Basic ' . $auth));`<br>
    `curl_setopt($ch, CURLOPT_USERAGENT, 'PHP-MCAPI/3.0');`<br>
    `curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);`<br>
    `curl_setopt($ch, CURLOPT_TIMEOUT, 10);`<br>
    `curl_setopt($ch, CURLOPT_POST, true);`<br>
    `curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);`<br>
    `curl_setopt($ch, CURLOPT_POSTFIELDS, $json_postData);`<br>
    `$result = curl_exec($ch);`<br>
    `$httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);`<br>
    `return $result;`<br>
`}`<br>
