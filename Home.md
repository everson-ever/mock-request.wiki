## Welcome to the mock-request wiki!

Mock Request is an `open source` project to create dynamically endpoints to methods (`GET`, `POST`, `PUT`, `DELETE`)
<br>

### Client

In Mock Request, `client` is a unique hash to identify some configuration of endpoints.<br>
A client is how `436bc7a6f4fba5e5a6b1adf5f3b7ad33` <br>
And a full endpoint is like `https://mock-request.com/436bc7a6f4fba5e5a6b1adf5f3b7ad33/dynamically/endpoint`

where:

- `436bc7a6f4fba5e5a6b1adf5f3b7ad33` is a client
- `/dynamically/endpoint` is a endpoint

### Endpoint
##### Each endpoint can be configured with these options below

- `endpoint` <br>
The `endpoint` is the path of the dynamically `Endpoint configuration` how /**client**/**endpoint**

- `request_method` <br>
Is a HTTP method that you want configure to the dynamically endpoint. The allowed method are (`GET`, `POST`, `PUT`, `DELETE`)

- `response_body` <br>
To this, when the endpoint is accessed the response will be the
configured `response_body` in the moment of endpoint creation

- `content_type` <br>
Is a content type of the response_body that you configured. The allowed content types are (`application/json`, `application/xml`, `text/plain`)

- `delay` <br>
You can also configure in how much time the response will be sended to the caller.
The value is in seconds, where the min delay is 0 second and the max value is 5 seconds.



### Example Dynamically endpoint using `Insomnia`

- Creating a client.
  - Make a POST request to `/api/v1/clients`. The response is like below
  - ![image](https://user-images.githubusercontent.com/38266228/164996933-cc17077e-29ca-4ac9-8a1a-bec280f2e720.png)

- Creating a endpoint
  - Add your client url to the body in the image below, and make a request to POST /api/v1/endpoints
    - ![image](https://user-images.githubusercontent.com/38266228/164997111-0b5c76be-5a7b-44c7-8eaf-7a820253b999.png)
  - The response is
    - ![image](https://user-images.githubusercontent.com/38266228/164997187-218aa480-3ec3-4748-bff9-4f76021e40f6.png)
- Now that tou have your endpoint, access it
  - ![image](https://user-images.githubusercontent.com/38266228/164997292-81410355-f464-45c9-a608-69151881d5fb.png)














