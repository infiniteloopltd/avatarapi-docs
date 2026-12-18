---
title: Avatar API Reference

language_tabs: # must be one of https://git.io/vQNgJ
  - shell
  - ruby
  - python
  - javascript

toc_footers:
  - <a href='https://www.avatarapi.com'>Sign Up for a Developer Account</a>


includes:
  - errors

search: true

code_clipboard: true

meta:
  - name: description
    content: Documentation for the Avatar API
---

# Usage

Welcome to the Avatar API. An API that can return a profile image, name and address from an email address. 
To get started, create an account on [Avatar API.com](https://www.avatarapi.com).

# Basic Usage

> Basic usage:

```ruby
require "uri"
require "net/http"

url = URI("https://avatarapi.com/v2/api.aspx")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Post.new(url)
request["Content-Type"] = "text/plain"
request.body = "{\"username\":\"YOUR_USERNAME\",\"password\":\"YOUR_PASSWORD\",\"email\":\"Coco_crocodile@outlook.com\"}"

response = https.request(request)
puts response.read_body

```

```python
import requests

url = "https://avatarapi.com/v2/api.aspx"

payload = "{\"username\":\"YOUR_USERNAME\",\"password\":\"YOUR_PASSWORD\",\"email\":\"Coco_crocodile@outlook.com\"}"
headers = {
  'Content-Type': 'text/plain'
}
response = requests.request("POST", url, headers=headers, data=payload)
print(response.text)

```

```shell
# With shell, you can just pass the correct header with each request
curl --location --request POST 'https://avatarapi.com/v2/api.aspx' \
--data-raw '{ 
    "username" : "YOUR_USERNAME",
    "password" : "YOUR_PASSWORD",
    "email" : "Coco_crocodile@outlook.com"
}'
```

```javascript
var request = require('request');
var options = {
  'method': 'POST',
  'url': 'https://avatarapi.com/v2/api.aspx',
  'headers': {
    'Content-Type': 'text/plain'
  },
  body: '{"username":"YOUR_USERNAME","password":"YOUR_PASSWORD","email":"Coco_crocodile@outlook.com"}'

};
request(options, function (error, response) {
  if (error) throw new Error(error);
  console.log(response.body);
});
```

> Make sure to replace YOUR_USERNAME and YOUR_PASSWORD with your credentials.

> The above command returns JSON structured like this:

```json
{
    "Name": "",
    "Image": "https://s3.avatarapi.com/fe975b72194e729e0883bab6f9d7e0d72c304fd2f28c9fe6a77afe840065aad7.gif",
    "Valid": true,
    "City": "",
    "Country": "",
    "IsDefault": true,
    "Success": true,
    "RawData": "",
    "Source": {
        "Name": "Microsoft"
    }
}
```

AvatarAPI requires a username and password, which is passed in the HTTP body as JSON in a HTTP POST. 
Each request will consume one or more credits, depending on the sources used, once you run out of 
credits, the API will return an error.


<aside class="notice">
 In the examples, the username and password will be dispayed as YOUR_USERNAME and YOUR_PASSWORD, but these
 must be replaced with the values from your own account. Similarly. sample email addresses in this documentation
 are ficticious and do not represent real people.
</aside>

## Specified providers

> Using specified providers:

```ruby
require "uri"
require "net/http"

url = URI("https://avatarapi.com/v2/api.aspx")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Post.new(url)
request["Content-Type"] = "text/plain"
request.body = "{\"username\":\"YOUR_USERNAME\",\"password\":\"YOUR_PASSWORD\",\"email\":\"Coco_crocodile@outlook.com\",\"provider\":\"Gravatar,Microsoft\"}"

response = https.request(request)
puts response.read_body

```

```python
import requests

url = "https://avatarapi.com/v2/api.aspx"

payload = "{\"username\":\"YOUR_USERNAME\",\"password\":\"YOUR_PASSWORD\",\"email\":\"Coco_crocodile@outlook.com\",\"provider\":\"Gravatar,Microsoft\"}"
headers = {
  'Content-Type': 'text/plain'
}
response = requests.request("POST", url, headers=headers, data=payload)
print(response.text)

```

```shell
# With shell, you can just pass the correct header with each request
curl --location --request POST 'https://avatarapi.com/v2/api.aspx' \
--data-raw '{ 
    "username" : "YOUR_USERNAME",
    "password" : "YOUR_PASSWORD",
    "provider" : "Gravatar,Microsoft",
    "email" : "Coco_crocodile@outlook.com"
}'
```

```javascript
var request = require('request');
var options = {
  'method': 'POST',
  'url': 'https://avatarapi.com/v2/api.aspx',
  'headers': {
    'Content-Type': 'text/plain'
  },
  body: '{"username":"YOUR_USERNAME","password":"YOUR_PASSWORD","email":"Coco_crocodile@outlook.com", "provider" : "Gravatar,Microsoft"}'

};
request(options, function (error, response) {
  if (error) throw new Error(error);
  console.log(response.body);
});
```

> The above command returns JSON structured like this:

```json
{
    "Name": "coco crocodile",
    "Image": "http://www.gravatar.com/avatar/90d0336f75e620d5ef8c4affbb2e9aac?s=181",
    "Valid": true,
    "City": "",
    "Country": "",
    "IsDefault": false,
    "Success": true,
    "RawData": "{\"entry\":[{\"hash\":\"90d0336f75e620d5ef8c4affbb2e9aac\",\"requestHash\":\"90d0336f75e620d5ef8c4affbb2e9aac\",\"profileUrl\":\"https:\/\/gravatar.com\/cococrocodile\",\"preferredUsername\":\"cococrocodile\",\"thumbnailUrl\":\"https:\/\/2.gravatar.com\/avatar\/90d0336f75e620d5ef8c4affbb2e9aac\",\"photos\":[{\"value\":\"https:\/\/2.gravatar.com\/avatar\/90d0336f75e620d5ef8c4affbb2e9aac\",\"type\":\"thumbnail\"}],\"last_profile_edit\":\"2023-09-24 15:57:45\",\"name\":{\"givenName\":\"coco\",\"familyName\":\"crocodile\",\"formatted\":\"coco crocodile\"},\"displayName\":\"Coco Crocodile\",\"urls\":[]}]}",
    "Source": {
        "Name": "Gravatar"
    }
}
```

> Make sure to replace YOUR_USERNAME and YOUR_PASSWORD with your credentials.

Optionally, you can pass a parameter named `provider` to AvatarAPI, which allows you to select the 
providers, and the order of the providers to be used in the search waterfall. Each provider is tested
in order, and if a match is found for the email address provided, then the API will return at that point. 

This feature allows you to fine-tune the operation of AvatarAPI, such that you can optimize for speed, cost
or comprehensivity. 

<aside class="notice">
 *Performance Tip*: You can include the optional parameter "parallel":"true" to search all specified providers
 in parallel. This will return a result much quicker, and often will return a more complete result, by combining
 profile elements of more than one provider. The downside is that the cost of the request will be higher, as you
 it will have the combined cost of all providers, not just the first provider that returns a result. 
</aside>

## Advanced settings

There are additional JSON elements that you can pass to the API that enable advanced functionality.

### Email Validation

If the element `AllowDefaultProfilePictures` is included in the JSON payload and set to TRUE, then providers will not
ignore placeholder profile pictures. This can be useful if AvatarAPI is being used to validate email addresses.

## Get Credits

To get your current credit balance, make a HTTP POST request to `https://www.avatarapi.com/v2/credits.aspx` with
your username and password in the JSON body. 

```ruby
require "uri"
require "net/http"

url = URI("https://avatarapi.com/v2/credits.aspx")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Post.new(url)
request["Content-Type"] = "text/plain"
request.body = "{\"username\":\"YOUR_USERNAME\",\"password\":\"YOUR_PASSWORD\"}"

response = https.request(request)
puts response.read_body

```

```python
import requests

url = "https://avatarapi.com/v2/credits.aspx"

payload = "{\"username\":\"YOUR_USERNAME\",\"password\":\"YOUR_PASSWORD\"}"
headers = {
  'Content-Type': 'text/plain'
}
response = requests.request("POST", url, headers=headers, data=payload)
print(response.text)

```

```shell
# With shell, you can just pass the correct header with each request
curl --location --request POST 'https://avatarapi.com/v2/credits.aspx' \
--data-raw '{ 
    "username" : "YOUR_USERNAME",
    "password" : "YOUR_PASSWORD"
}'
```

```javascript
var request = require('request');
var options = {
  'method': 'POST',
  'url': 'https://avatarapi.com/v2/credits.aspx',
  'headers': {
    'Content-Type': 'text/plain'
  },
  body: '{"username":"YOUR_USERNAME","password":"YOUR_PASSWORD"}'

};
request(options, function (error, response) {
  if (error) throw new Error(error);
  console.log(response.body);
});
```

> Make sure to replace YOUR_USERNAME and YOUR_PASSWORD with your credentials.

> The above command returns JSON structured like this:

```json
{
    "email": "you@company.com",
    "credits": 1000
}
```



# Providers

## Get All Providers

```ruby
require "uri"
require "net/http"

url = URI("https://www.avatarapi.com/v2/providers.aspx")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Get.new(url)

response = https.request(request)
puts response.read_body

```

```python
import requests

url = "https://www.avatarapi.com/v2/providers.aspx"

payload={}
headers = {}

response = requests.request("GET", url, headers=headers, data=payload)

print(response.text)
```

```shell
curl --location --request GET 'https://www.avatarapi.com/v2/providers.aspx'
```

```javascript
var request = require('request');
var options = {
  'method': 'GET',
  'url': 'https://www.avatarapi.com/v2/providers.aspx',
  'headers': {
  }
};
request(options, function (error, response) {
  if (error) throw new Error(error);
  console.log(response.body);
});

```

> The above command returns JSON structured like this:

```json
[
    {
        "Name": "Adobe",
        "Cost": 1,
        "ExpectedProfileFields": [
            "Image"
        ]
    },
    {
        "Name": "Cache",
        "Cost": 0,
        "ExpectedProfileFields": [
            "Image",
            "Address",
            "Name"
        ]
    }
    ...
]
```

This endpoint retrieves all providers, this allows you to fine-tune your requests to AvatarAPI to 
optimize for speed, cost, or coverage. You can also decide which providers to use that match your
business case. If your use case requires a user's full name, then you shouldn't use any providers
that do not return this - or conversely, if you do not require the user's name, but need to optimize
for speed and cost, then you shouldn't use a provider that are costly, but return superflous data.

If you do not specify the providers you wish to use, then the order will default to;
Cache, Microsoft, MailRU, QQ, Naver, Google, Adobe, Gravatar, Teams, Trello, GitHub, Libavatar, Sleeper, Asics, IMVU, GoWish, then GitLab. Providers that only cover specific email domains (Microsoft, MailRU, QQ and Naver) come first because they are skipped instantly for other addresses; the rest are ordered by how often they find a match.

Providers are called in order, and the API returns as soon as one of them finds a match. You are only charged
the cost of the provider that found the match: providers that find nothing cost nothing, and results served
from Cache are free. If no provider finds a match, the request is free. (The one exception: with
`AllowDefaultProfilePictures` set, a placeholder picture counts as a match and costs 1 credit.) Each provider
is given up to 5 seconds before the API moves on to the next.

The order therefore decides which provider answers, and so the price, the data returned and how quickly
you get it. Put the providers that matter most for your use case first.

## Provider Raw Data

Most providers also return raw data in the response payload, this raw data is typically JSON, but can
also be XML. The raw data is subject to change, and the exact format of the raw data is beyond the scope
of AvatarAPI, however, it may be used to obtain much richer information about a profile, given that you
should have adequate controls to ensure that your application is not dependent on the format and consistency
of this Raw data.

On the right hand side, is some examples of Raw Data that you can expect from various providers:

The table below summarises each provider. Cost is in credits, and is only charged when the provider returns a result. The live list, including costs, is always available from the [Get All Providers](#get-all-providers) endpoint.

Provider | Cost | Returns | Coverage
--------- | ---- | ------- | --------
Cache | 0 | Image, Name, Address | Previously found profiles. Fast and free; may be out of date.
Google | 1 | Image, Name | Google accounts (Gmail and Google Workspace).
Microsoft | 1 | Image | Only @outlook, @hotmail, @live and @msn addresses.
[Teams](#raw-data-teams) | 2 | Image, Name | Microsoft Teams users.
[Gravatar](#raw-data-gravatar) | 1 | Image, Name | Gravatar / WordPress profiles.
Libavatar | 1 | Image | Libravatar federated avatars.
[Adobe](#raw-data-adobe) | 1 | Image | Adobe accounts.
[Zoho](#raw-data-zoho) | 1 | Image | Zoho accounts.
[GitHub](#raw-data-github) | 1 | Image, Name | GitHub users with a public email address.
[GitLab](#raw-data-gitlab) | 1 | Image, Name | GitLab.com users with a public email address.
MailRU | 1 | Image | Only @mail.ru, @inbox.ru, @list.ru, @bk.ru, @internet.ru, @xmail.ru, @vk.com and @vk.ru addresses.
QQ | 1 | Image, Name | Only numeric @qq.com addresses (the QQ number).
[Naver](#raw-data-naver) | 1 | Image, Name | Only @naver.com addresses. Name is the Naver nickname.
[Trello](#raw-data-trello) | 1 | Image, Name | Trello members.
[GoWish](#raw-data-gowish) | 1 | Image, Name | GoWish wishlist profiles.
[IMVU](#raw-data-imvu) | 1 | Image, Name | IMVU users.
[Notion](#raw-data-notion) | 3 | Image, Name | Notion users.
[Asics](#raw-data-asics) | 1 | Image, Name | ASICS Runkeeper users.
[Sleeper](#raw-data-sleeper) | 1 | Image, Name | Sleeper fantasy sports users.
[BeatStars](#raw-data-beatstars) | 10 | Image, Name | BeatStars users.
FavIcon | 1 | Image | The website icon of the email's domain. Useful for business addresses.
PersonDB | 2 | Name, Address | Name, city and country from AvatarAPI's own people database.
[Whois](#raw-data-whois) | 2 | Name, Address | Domain registrant records that list the email address.
[Virk.dk](#raw-data-virk-dk) | 1 | Name, Address | Danish company register (CVR) entries that list the email address.

Google, Microsoft, Libavatar, MailRU, QQ, FavIcon and PersonDB do not return additional Raw Data.

> <a id="raw-data-adobe" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Adobe

```json
[
    {
        "type": "individual",
        "authenticationMethods": [
            {
                "id": "google",
                "url": "https://adobeid-na1.services.adobe.com/renga-idprovider/social/v2/signin/google"
            }
        ],
        "status": {
            "code": "active",
            "reason": null
        },
        "images": {
            "50": "https://example.com/img/profile/avatars/generic-50.png?cb=264615658",
            "100": "https://example.com/img/profile/avatars/generic-100.png?cb=264615658",
            "115": "https://example.com/img/profile/avatars/generic-115.png?cb=264615658",
            "138": "https://example.com/img/profile/avatars/generic-138.png?cb=264615658",
            "230": "https://example.com/img/profile/avatars/generic-230.png?cb=264615658",
            "276": "https://example.com/img/profile/avatars/generic-276.png?cb=264615658"
        },
        "hasT2ELinked": false
    }
]

```

> <a id="raw-data-gravatar" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Gravatar

```json
{
    "entry": [
        {
            "hash": "abcdef1234567890abcdef1234567890",
            "requestHash": "abcdef1234567890abcdef1234567890",
            "profileUrl": "https://gravatar.com/genericuser",
            "preferredUsername": "genericuser",
            "thumbnailUrl": "https://2.gravatar.com/avatar/abcdef1234567890abcdef1234567890",
            "photos": [
                {
                    "value": "https://2.gravatar.com/avatar/abcdef1234567890abcdef1234567890",
                    "type": "thumbnail"
                }
            ],
            "last_profile_edit": "2023-09-24 15:57:45",
            "name": {
                "givenName": "generic",
                "familyName": "user",
                "formatted": "generic user"
            },
            "displayName": "Generic User",
            "urls": []
        }
    ]
}
```

> <a id="raw-data-zoho" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Zoho

```json
{
    "lookup": {
        "identifier": "12345678",
        "loginid": "john.doe@examplecorp.com",
        "modes": {
            "allowed_modes": [
                "password",
                "email"
            ],
            "email": {
                "data": [
                    {
                        "e_email": "abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef",
                        "email": "jo**********oe@example****.c**"
                    }
                ],
                "count": 1
            }
        },
        "doc_link": "https://zurl.to/contactadmin_signin",
        "digest": "abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef",
        "admin": "ad&#x2a;&#x2a;&#x2a;&#x2a;in&#x40;example&#x2a;&#x2a;&#x2a;&#x2a;.c&#x2a;&#x2a;",
        "href": "https://accounts.zoho.com/signin/v2/lookup/john.doe@examplecorp.com"
    },
    "status_code": 201,
    "code": "U200",
    "resource_name": "lookup",
    "message": "User exists"
}

```

> <a id="raw-data-github" style="display:block;position:relative;top:-60px;visibility:hidden"></a>GitHub

```json
{
    "total_count": 1,
    "incomplete_results": false,
    "items": [
        {
            "login": "JohnDoe123",
            "id": 1234567,
            "node_id": "MDQ6VXNlcjEyMzQ1Njc=",
            "avatar_url": "https://avatars.githubusercontent.com/u/1234567?v=4",
            "gravatar_id": "",
            "url": "https://api.github.com/users/JohnDoe123",
            "html_url": "https://github.com/JohnDoe123",
            "followers_url": "https://api.github.com/users/JohnDoe123/followers",
            "following_url": "https://api.github.com/users/JohnDoe123/following{/other_user}",
            "gists_url": "https://api.github.com/users/JohnDoe123/gists{/gist_id}",
            "starred_url": "https://api.github.com/users/JohnDoe123/starred{/owner}{/repo}",
            "subscriptions_url": "https://api.github.com/users/JohnDoe123/subscriptions",
            "organizations_url": "https://api.github.com/users/JohnDoe123/orgs",
            "repos_url": "https://api.github.com/users/JohnDoe123/repos",
            "events_url": "https://api.github.com/users/JohnDoe123/events{/privacy}",
            "received_events_url": "https://api.github.com/users/JohnDoe123/received_events",
            "type": "User",
            "site_admin": false,
            "score": 1.0
        }
    ]
}

```

> <a id="raw-data-teams" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Teams

```json
{
  "sheam47@hotmail.com": {
    "userProfiles": [
      {
        "isShortProfile": false,
        "phoneHashes": [],
        "emailHashes": [
          "uByCUImVVpqDuiuYGpI3OX8nMRw0JiVaiwSx84EzEx4="
        ],
        "imageUri": "https://substrate.office.com/profile/v1.0/users/cid:358D3FBCDBFA1768/image/$value?hashKey=''",
        "isBlocked": false,
        "cid": "358D3FBCDBFA1768",
        "userPrincipalName": "live:sheam47",
        "givenName": "Séamus",
        "surname": "Moran",
        "phonesInfo": [],
        "emailsInfo": [],
        "displayName": "Séamus Moran",
        "type": "TFLUser",
        "mri": "8:live:sheam47",
        "objectId": "00000000-0000-0000-358d-3fbcdbfa1768"
      }
    ],
    "status": "Success"
  }
}

```

> <a id="raw-data-gitlab" style="display:block;position:relative;top:-60px;visibility:hidden"></a>GitLab

```json
[
  {
    "id": 1234567,
    "username": "janedoe",
    "public_email": "jane.doe@example.com",
    "name": "Jane Doe",
    "state": "active",
    "locked": false,
    "avatar_url": "https://secure.gravatar.com/avatar/0123456789abcdef0123456789abcdef?s=80&d=identicon",
    "web_url": "https://gitlab.com/janedoe"
  }
]
```

> <a id="raw-data-naver" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Naver

```json
{
  "blogId": "janedoe",
  "blogName": "Jane's blog",
  "displayNickName": "Jane(janedoe)",
  "nickName": "Jane",
  "officialBlog": false,
  "powerBlog": false,
  "dayVisitorCount": 0,
  "subscriberCount": 15,
  "totalVisitorCount": 542,
  "profileImagePath": "https://blogpfthumb-phinf.pstatic.net/MjAyNDEwMzBfMjAz/MDAxNzMwMjQ5MDYx.example.JPEG/profileImage.jpg",
  "naverId": "janedoe"
}
```

> <a id="raw-data-trello" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Trello

```json
[
  {
    "id": "5f0c1a2b3c4d5e6f7a8b9c0d",
    "avatarHash": "0123456789abcdef0123456789abcdef",
    "avatarUrl": "https://trello-members.s3.amazonaws.com/5f0c1a2b3c4d5e6f7a8b9c0d/0123456789abcdef0123456789abcdef",
    "fullName": "Jane Doe",
    "initials": "JD",
    "username": "janedoe12345",
    "confirmed": true,
    "dateLastActive": "2025-02-27T16:02:11.035Z",
    "memberType": "normal"
  }
]
```

> <a id="raw-data-gowish" style="display:block;position:relative;top:-60px;visibility:hidden"></a>GoWish

```json
{
  "id": "aBcDeFgHiJkLmNoP",
  "firstName": "Jane",
  "lastName": "Doe",
  "profileImage": "https://img.gowish.com/gowish-prod-storage/files/00/11/22/33/example.jpeg",
  "friendship": null,
  "__typename": "PublicProfile"
}
```

> <a id="raw-data-imvu" style="display:block;position:relative;top:-60px;visibility:hidden"></a>IMVU

```json
{
  "created": "2025-03-21T15:51:52Z",
  "gender": "f",
  "display_name": "Jane D",
  "age": 30,
  "country": "GB",
  "avatar_image": "https://api.imvu.com/image_avatar/user-123456789_abcdef12",
  "avatar_portrait_image": "https://api.imvu.com/image_avatar/user-123456789_abcdef12?view=dressup_front_heads",
  "is_vip": false,
  "username": "JaneDoe",
  "tagline": "Hello",
  "thumbnail_url": "https://webasset-akm.imvu.com/resized_image/duserimages/s300x300/example.jpg",
  "online": false
}
```

> <a id="raw-data-notion" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Notion

```json
{
  "id": "00000000-0000-0000-0000-000000000000",
  "version": 5,
  "email": "jane.doe@example.com",
  "profile_photo": "https://s3-us-west-2.amazonaws.com/public.notion-static.com/example/photo.jpg",
  "onboarding_completed": true,
  "name": "Jane Doe"
}
```

> <a id="raw-data-asics" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Asics

```json
{
  "users": [
    {
      "id": 12345678,
      "displayName": "Jane Doe",
      "avatarUrl": "https://profile-pic.runkeeper.com/example_lrg.jpg",
      "creationDate": 1744466452008,
      "profilePrivacy": "public",
      "publicTotalActivities": 12,
      "totalDistance": 84.2,
      "distanceUnits": "km"
    }
  ],
  "resultCode": 0
}
```

> <a id="raw-data-sleeper" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Sleeper

```json
{
  "real_name": null,
  "user_id": "1234567890123456789",
  "avatar": "0123456789abcdef0123456789abcdef",
  "display_name": "janedoe",
  "has_email": true,
  "has_password": true,
  "has_phone": false,
  "masked_email": "j*****e@example.com",
  "masked_phone": null
}
```

> <a id="raw-data-beatstars" style="display:block;position:relative;top:-60px;visibility:hidden"></a>BeatStars

```json
{
  "email": "jane.doe@example.com",
  "username": "janedoe",
  "artwork": {
    "url": "https://content.beatstars.com/users/prod/1234567/image/example.jpg",
    "__typename": "Image"
  },
  "__typename": "ProfileDetails"
}
```

> <a id="raw-data-whois" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Whois

```json
{
  "total_Result": 1,
  "total_Pages": 1,
  "current_Page": 1,
  "whois_domains_historical": [
    {
      "num": 1,
      "status": true,
      "domain_name": "example.com",
      "create_date": "2000-08-27",
      "expiry_date": "2027-08-27",
      "domain_registrar": {
        "iana_id": "472",
        "registrar_name": "Example Registrar Inc"
      },
      "registrant_contact": {
        "name": "Jane Doe",
        "city": "Dublin",
        "state": "Dublin",
        "zip_code": "D02 XY45",
        "country_name": "Ireland",
        "country_code": "IE",
        "email_address": "jane.doe@example.com",
        "phone": "+35312345678"
      }
    }
  ]
}
```

> <a id="raw-data-virk-dk" style="display:block;position:relative;top:-60px;visibility:hidden"></a>Virk.dk

```json
{
  "cvrNummer": 12345678,
  "navne": [
    {
      "navn": "Jane Doe Consulting",
      "periode": {
        "gyldigFra": "2014-07-01",
        "gyldigTil": null
      }
    }
  ],
  "beliggenhedsadresse": [
    {
      "landekode": "DK",
      "vejnavn": "Eksempelvej",
      "husnummerFra": 20,
      "postnummer": 2500,
      "postdistrikt": "Valby",
      "kommune": {
        "kommuneKode": 101,
        "kommuneNavn": "KØBENHAVN"
      }
    }
  ],
  "elektroniskPost": [
    {
      "kontaktoplysning": "jane.doe@example.com"
    }
  ]
}
```

### HTTP Request

`GET https://www.avatarapi.com/v2/providers.aspx`


<aside class="success">
 This endpoint does not require authentication, and has no associated credit cost,
 new sources may be added over time, and the cost may change. A cost of 0 indicates that
 the particular source does not consume any credits when used (i.e. "Cache"). We recommend
 using "Cache" as the first source in your provider chain, since it is both fast and free.
 However, this may return user details that may have changed with respect to their current
 status. 
</aside>
