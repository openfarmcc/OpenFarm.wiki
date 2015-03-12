# Set Up an Amazon S3 Bucket for Use with OpenFarm

## About the Openfarm Setup

OpenFarm uses Amazon S3 for cloud storage of media files such as profile and guide images.

OpenFarm has a server-side permission policy that Rails and PaperClip use when deleting / updating images and a &ldquo;client-side&rdquo; policy for users to dump unprocessed media into.

## Why Have We Done It This Way?

This setup is slightly more complicated than a direct upload setup, but creates a number of benefits such as:

  * It frees web workers from the resource-intensive task of accepting large file uploads.
  * It allows OpenFarm to be hosted on services like Heroku, where there is a 30 second request timeout.
  * It allows the API to accept URLs of files hosted elsewhere (not just S3, but services like Imgur/Wordpress, etc.)
  * By POSTing URLs instead of files, we can defer the process of downloading/cropping/resizing images to a background worker which creates a better experience for API and Website users.
  * We can pay a third party (currently S3) to manage the file storage infrastructure, which frees up developers to work on more pertinent tasks and features.

## A Step-by-Step Guide to Client-Side Setup for S3

 1. Create a new S3 bucket. ([Search Google](https://www.google.com/search?q=how+to+create+a+new+s3+bucket&oq=how+to+create+a+new+s3+bucket) if you don&#8217;t know how to do this.)
 1. In the Bucket settings panel, select **Permissions** > **Edit CORS config**. Paste in the configuration XML snippet shown below on this page under the heading &ldquo;CORS Config&rdquo;.
 1. Create an IAM user for the S3 bucket (click under **My Account** > **Security Credentials** in the top right). _Be sure to copy these credentials now. It is your only chance to do so._
 1. Paste the credentials into the file `config/app_environment_variables.rb`. See `config/app_environment_variables.rb.example` for more information on how to set up this file correctly.
 1. Create the IAM permissions listed in the &ldquo;IAM Policy - Client&rdquo; section below.
 1. Create the IAM permissions listed in the &ldquo;IAM Policy - Server&rdquo; section below.
 1. Your bucket should be ready to take uploads at this point.
 1. (Suggested, not required) Under the **lifecycle** tab in your S3 bucket, set objects within `temp/` to expire after a day. If you don&#8217;t do this, they will pile up.
 1. Raise an issue when this doesn&#8217;t work.

### CORS Config
This is the XML snippet you should paste into your CORS config in the course of following the instructions above:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <CORSRule>
        <AllowedOrigin>*</AllowedOrigin>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedHeader>*</AllowedHeader>
    </CORSRule>
</CORSConfiguration>
```

### IAM Policy - Client

These are the IAM client permissions you should set in the course of following the instructions above.

**Note:** You need to replace the part that says `YOUR_NAME_HERE` with your name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:PutObjectAcl"],
      "Resource": "arn:aws:s3:::YOUR_NAME_HERE/temp/*"
    }
  ]
}
```

### IAM Policy - Server

These are the IAM server permissions you should set in the course of following the instructions above.

**Note:** You need to replace the part that says `YOUR_NAME_HERE` with your name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:DeleteObject",
        "s3:DeleteObjectVersion",
        "s3:GetObject",
        "s3:GetObjectAcl",
        "s3:PutObject",
        "s3:PutObjectAcl"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR_NAME_HERE/*"
      ]
    }
  ]
}
```