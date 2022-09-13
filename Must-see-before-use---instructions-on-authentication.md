## How to get Signature

The method is: connect the three items of token, secret and timestamp through "-" into a new string, and then convert it into a hexadecimal utf-8 encoded string through MD5 encoding

The Python example is as follows:
````python
md5('-'.join([token, secret, timestamp]).encode('utf-8')).hexdigest()
````

## Step-by-step Explanation

The first step is to get the Secret

````python
token = '260d0421********7a939f41'
response = requests.request(
    'post',
    url='http://127.0.0.1:8000/api/verification/?token={}'.format(token))
secret = response.json().get('secret')
````

At this time, the secret provided by the server is obtained, and then the three items of token, secret and timestamp are synthesized into Signature

````python
timestamp = str(int(time.time()))
signature = md5('-'.join([token, secret, timestamp]).encode('utf-8')).hexdigest()
````

Finally, request the API through the POST method with these three parameters, note that it needs to be submitted in JSON format

````python
headers = {"Content-Type": 'application/json'}
payload = json.dumps({
    'token': token,
    'timestamp': timestamp,
    'signature': signature
})
url = 'http://127.0.0.1:8000/api/phishing/'
response = requests.request('post', url=url, headers=headers, data=payload)
````

## Full Sample Code

````python
import json
import requests
from hashlib import md5

token = '260d0421********7a939f41'
response = requests.request(
    'post',
    url='http://127.0.0.1:8000/api/verification/?token={}'.format(token))
secret = response.json().get('secret')
timestamp = str(int(time.time()))
signature = md5('-'.join([token, secret, timestamp]).encode('utf-8')).hexdigest()
headers = {"Content-Type": 'application/json'}
payload = json.dumps({
    'token': token,
    'timestamp': timestamp,
    'signature': signature
})
url = 'http://127.0.0.1:8000/api/phishing/'
response = requests.request('post', url=url, headers=headers, data=payload)
````