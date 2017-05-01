# Exercise 1

## Further information

Here you can see the lecture 1 [slides](https://github.com/micromata/webengineering-2017/blob/master/slides/2017-04-24-webengineering.pdf). 
And here you can find the lecture 1 [video](https://www.youtube.com/watch?v=FmkrTbNu9yc).

## Tasks

1. Import code
2. Github
3. Github >> Your own project
4. HTTP
5. Improve post data structure
6. Improve adding new posts
7. Retrieve a single post
8. Delete posts
9. Deploy to heroku

Most tasks just require the code to be copied, adjusted and pushed to a new repository. Later the code also will be deployed to heroku. You can see the code in my [repository](https://github.com/hoechp/webengineering-2017). The slides and video give a brief walkthrough through most of the issues. The only exception is task #4: 'HTTP', where you have to answer a few simple questions, to show that you understand basic principles of HTTP.

## Questions and answers of the task 'HTTP':

### What is HTTP?
> The Hypertext Transfer Protocol (HTTP) is an application protocol for distributed, collaborative, and hypermedia information systems. HTTP is the foundation of data communication for the World Wide Web. Hypertext is structured text that uses logical links (hyperlinks) between nodes containing text. HTTP is the protocol to exchange or transfer hypertext.

Source: [Wikipedia](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol)
### How can you see what data is transferred between your browser and the server?

For example with plugins like postman or in the browser debugger (usually F12 -> network tab).
### What types of HTTP verbs exist?

| HTTP request method (or 'verb') | description  |
|---|---|
| GET  | The GET method requests a representation of the specified resource. Requests using GET should only retrieve data.  |
| HEAD  | The HEAD method asks for a response identical to that of a GET request, but without the response body. |
| POST  | The POST method is used to submit an entity to the specified resource, often causing a change in state or side effects on the server. |
| PUT | The PUT method replaces all current representations of the target resource with the request payload. |
| DELETE | The DELETE method deletes the specified resource. |
| CONNECT | The CONNECT method establishes a tunnel to the server identified by the target resource. |
| OPTIONS | The OPTIONS method is used to describe the communication options for the target resource. |
| TRACE | The TRACE method performs a message loop-back test along the path to the target resource. |
| PATCH | The PATCH method is used to apply partial modifications to a resource.  |

Source: [MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

### What HTTP status groups exist?

| HTTP status group | description |
|---|---|
| 1xx Info / Informational | Request received, continuing process |
| 2xx Success / OK | The action was successfully received, understood, and accepted |
| 3xx Redirect | Further action must be taken in order to complete the request |
| 4xx Client Error | The request contains bad syntax or cannot be fulfilled |
| 5xx Server Error | The server failed to fulfill an apparently valid request |

Source: [AskApache](http://www.askapache.com/net/http-status-codes/#HTTP_Status_Codes)