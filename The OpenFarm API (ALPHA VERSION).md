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

## How Do I Upload Images and Files to the API?

### File Uploads (The Easy Way)

 1. Host the image somewhere else (Your own server, Imgur, Photobucket, Flickr, whatever...)

 2. Post the fully formed image URL to the API as an attribute (Eg: if you are making a `guide` set `{"featured_image":"http://lolcats.com/icanhaz.png"}` within the appropriate field. [Here is an example from the API docs](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md#post-apiguides-1).

 3. A background worker will come download the supplied URL and copy it over to our file hosting server with via delayed job.

### File Uploads (The Less Easy Way)

 1. Make an authenticated GET request to `/api/aws`. The response contains the following fields:
   * A security signature ("signature" field)
   * A security policy ("policy" field)
   * An AWS public access key ("key" field)

 2. Do an HTTP Form post with the following fields:
   * `success_action_status` set to `201`. If not set, AWS will not give you an XML response, which is needed to know the fully formed URL of your temp file.
   * `key` set to `temp/SOME_UNIQUE_IDENTIFIER.jpg`. This is the filename of your tempfile. Client side users are only allowed to put files into the `temp/` folder.
   * `acl` key set to `public-read`.
   * `Content-Type` usually set to something such as `image/jpeg`
   * `AWSAccessKeyId` set to the `key` given in step 1.
   * `policy` set using the `policy` key in step 1.
   * `signature` set using security signature from step 1.
   * `file` the binary image you are uploading.

 3. Parse the URL out of the XML response from step 2. You have 24 hours to POST this URL as the `featured_image` field of a guide.

## API Usage Examples

We use an automatic documentation generator that shows example API requests based off of test cases in our test suite.

#### Some usage examples:
 
 * [Find a Crop](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md#get-apicrops)
 * [Create a Guide (with an image)](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md#post-apiguides-1)
 * [Update a Guide](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md#put-apiguides5443cfd9736d61104bd00000)

You can view all possible API interactions in [the API documentation file](https://github.com/FarmBot/OpenFarm/blob/master/api_docs.md)