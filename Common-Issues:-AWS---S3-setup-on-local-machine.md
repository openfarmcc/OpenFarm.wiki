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
 1. In the Bucket settings panel, select **Permissions** > **Add CORS Configuration**. <br /> ![Add CORS Configuration](https://cloud.githubusercontent.com/assets/4491168/6646919/b39599c8-c986-11e4-937e-c48f7a426f5f.png)
 1. Replace the sample configuration by pasting in the following configuration:<blockquote><pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/"&gt;
    &lt;CORSRule&gt;
        &lt;AllowedOrigin&gt;\*&lt;/AllowedOrigin&gt;
        &lt;AllowedMethod&gt;POST&lt;/AllowedMethod&gt;
        &lt;AllowedMethod&gt;PUT&lt;/AllowedMethod&gt;
        &lt;AllowedHeader&gt;\*&lt;/AllowedHeader&gt;
    &lt;/CORSRule&gt;
&lt;/CORSConfiguration&gt;</pre></blockquote> ![CORS Configuration Editor](https://cloud.githubusercontent.com/assets/4491168/6646921/b39e53ce-c986-11e4-9db0-1b67ee9ac21a.png)
 1. Click **Save**. Click **Close**.
 1. Create an IAM user for the S3 bucket. Select **_my account_** > **Security Credentials** in the top right of the page, then click **Get Started with IAM Users** in the pop-up dialog. <br /> ![Security Credentials](https://cloud.githubusercontent.com/assets/4491168/6646924/b3ace984-c986-11e4-875e-471f8b78d09a.png) ![Get Started with IAM Users](https://cloud.githubusercontent.com/assets/4491168/6646923/b3a9ca7e-c986-11e4-91c5-cdde989ada9b.png)
 1. Click **Create New Users**. Enter at least one user name, and check the **Generate an access key for each user** checkbox if it is not already checked. Click **Create**. <br /> ![Create User](https://cloud.githubusercontent.com/assets/4491168/6646922/b3a0fcf0-c986-11e4-91f8-99eed1b6380d.png)
 1. Click **Show User Security Credentials**. _Be sure to copy these credentials to some local textfile now. It is your only chance to do so._ You can download the credentials to a local file or simply copy-and-paste. Click **Close**. <br /> ![Show User Security Credentials](https://cloud.githubusercontent.com/assets/4491168/6646925/b3afe152-c986-11e4-87bf-d9c18bb46386.png)
 1. Add the credentials to the file `config/app_environment_variables.rb`. The correct format is like this, though your bucket name and key values will be different:<pre>
ENV['S3_BUCKET_NAME']        = 'mybucketname'
ENV['S3_ACCESS_KEY']         = 'ABCDEFGHIJKLMNOPQRST'
ENV['S3_SECRET_KEY']         = 'a+/1SHdo8DbWX9/aBcDeFgHIjKLmnOpqrSTuVwx+'</pre>
 1. Click the user name of the user you have just created.
 1. Create the IAM permissions listed in the &ldquo;IAM Policy - Client&rdquo; section below.
 1. Create the IAM permissions listed in the &ldquo;IAM Policy - Server&rdquo; section below.
 1. Your bucket should be ready to take uploads at this point.
 1. (Suggested, not required) Under the **lifecycle** tab in your S3 bucket, set objects within `temp/` to expire after a day. If you don&#8217;t do this, they will pile up.
 1. Raise an issue when this doesn&#8217;t work.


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