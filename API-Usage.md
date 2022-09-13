# API Usage

## Basic API

### Get Secret

- url: /api/verification/
- method: POST
- data: args

#### Parameter List

| Parameters | Type | Description |
| --- | --- | --- |
| token | str | Token, user can get by registering |

#### Returns the Result Parameter List

| Parameters | Type | Description |
| --- | --- | --- |
| code | int | The code used to determine success |
| msg | str | Description, returned in case of failure, used to view the reason for failure |
| secret | str | Secret key, returned when successful, used to access the business API |

####  Testing Method

````python
token = '260d0421********7a939f41'
url = 'http://127.0.0.1:8000/api/verification/?token={}'.format(token)
response = requests.request('post',url=url)
secret = response.json().get('secret')
````

#### Return Example

Successful example

````json
{
    "code": 200,
    "secret": "a972a332********77b2c13c"
}
````

Example of failure

````json
{
    "code": 301,
    "msg": "Incorrect token entered."
}
````

### Subscription API

- url: /api/subscribe/
- method: POST
- data: json

#### Parameter List

| Parameters | Type | Description |
| --- | --- | --- |
| username | str | username |
| type | int | Subscription method (email, site letter) |
| content | list | Subscription content |

#### Testing Method

````python
url = "http://127.0.0.1:8000/api/subscribe/"
payload={
    'username': 'hello',
    'type': 1,
    'content': [
        'ip',
        'address',
        'e-mail'
    ]
}
headers = {
    'Content-Type': 'application/json'
}
response = requests.request("POST", url, headers=headers, data=payload)
````

## Business API

### Phishing API

- url: /api/v1/phishing/
- method: POST

#### Parameter List

| Parameters | Type | Description |
| --- | --- | --- |
| token | str | Token, which can be obtained by registered users |
| timestamp | str | Timestamp, such as 1662952368 |
| signature | str | Signature, after obtaining the secret through the authentication interface, it is generated according to certain rules |

#### Testing Method

````python
url = "http://127.0.0.1:8000/api/v1/phishing/"
headers = {
    "Content-Type": "application/json"
}
payload = json.dumps({
    "token": "260d0421********7a939f41",
    "timestamp": "1662952368",
    "signature": "f43f4525********af7af30a"
})

response = requests.request("POST", url, headers=headers, data=payload)
````

#### Return Example

Successful example

````json
{
    "result": [
        {
            "timestamp": 1662567590,
            "domain": "http://lun.d356xzuxasms5v.amplifyapp.com",
            "ip": "13.225.214.9"
        },
        {
            "timestamp": 1662567560,
            "domain": "http://bnmcellli.net",
            "ip": "2606:4700:3031::6815:331f"
        },
        {
            "timestamp": 1662567533,
            "domain": "http://53131.ru.com",
            "ip": "172.94.68.49"
        }
    ]
}
````

Example of failure

````json
{
    "code": 300,
    "msg": "Verification failed!"
}
````

### Botnet API

- url: /api/v1/botnet/
- method: POST

#### Parameter List

| Parameters | Type | Description |
| --- | --- | --- |
| token | str | Token, which can be obtained by registered users |
| timestamp | str | Timestamp, such as 1662952368 |
| signature | str | Signature, after obtaining the secret through the authentication interface, it is generated according to certain rules |

#### Testing Method

````python
url = "http://127.0.0.1:8000/api/v1/botnet/"
headers = {
    "Content-Type": "application/json"
}
payload = json.dumps({
    "token": "260d0421********7a939f41",
    "timestamp": "1662952368",
    "signature": "f43f4525********af7af30a"
})

response = requests.request("POST", url, headers=headers)
````

#### Return Example

Successful example

````json
{
    "result": [
        {
            "as_name": "SINGTEL-FIBRE Singtel Fibre Broadband",
            "as_number": 9506,
            "country": "SG",
            "first_seen": 1662654824,
            "hostname": "bb121-7-223-38.singnet.com.sg",
            "ip_address": "121.7.223.38",
            "last_online": 1662652800,
            "malware": "QakBot",
            "port": 2222,
            "status": "online"
        },
        {
            "as_name": "FASTNET-AS-ID Linknet-Fastnet ASN",
            "as_number": 23700,
            "country": "ID",
            "first_seen": 1662662662,
            "hostname": null,
            "ip_address": "139.195.63.45",
            "last_online": 1662652800,
            "malware": "QakBot",
            "port": 2222,
            "status": "online"
        },
        {
            "as_name": "MULTIMEDIA-AS",
            "as_number": 47402,
            "country": "BG",
            "first_seen": 1662674056,
            "hostname": null,
            "ip_address": "84.238.253.171",
            "last_online": 1662652800,
            "malware": "QakBot",
            "port": 443,
            "status": "offline"
        }
    ]
}
````

Example of failure

````json
{
    "code": 300,
    "msg": "Verification failed!"
}
````