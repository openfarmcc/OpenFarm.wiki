## Overview

OpenFarm provides users with a publicly accessible RESTful JSON API. **This API is still in an alpha state**. The API can and will change abruptly and without notice.

## Cross Origin Resource Sharing (CORS)

The OpenFarm API [supports CORS](http://enable-cors.org/). This means that browsers can contact the OpenFarm API directly without the need of a trusted proxy / intermediary on the backend.

## Token Authentication

Currently, the API supports authentication via token authentication. Tokens auto expire 30 days after their creation date, at which point a user must re-authenticate with the server.

 * [Create a token](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md#post-apitoken)
 * [Destroy a token](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md#delete-apitoken)

Auth tokens are inserted as a request header with the following format: `Authorization: Token token=YOUR_TOKEN_HERE`.

Example: `Authorization: Token token=fred@yahoo.com:123xycsefsdfsdfsdffs`

## API Usage Examples

We use an automatic documentation generator that shows example API requests based off of test cases in our test suite.

#### Some usage examples:
 
 * [Find a Crop](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md#get-apicrops)
 * [Create a Guide (with an image)](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md#post-apiguides-1)
 * [Update a Guide](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md#put-apiguides5443cfd9736d61104bd00000)

You can view all possible API interactions in [the API documentation file](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md)