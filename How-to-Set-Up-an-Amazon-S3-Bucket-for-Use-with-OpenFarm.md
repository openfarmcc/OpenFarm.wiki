## About the Openfarm Setup

OpenFarm uses Amazon S3 for cloud storage of media files such as profile and guide images.

OpenFarm has a server-side permission policy that Rails and PaperClip use when deleting / updating images and a &ldquo;client-side&rdquo; policy for users to dump unprocessed media into.

__*NOTE: You should not need to set up AWS to do image uploading on your local instance. On development environments OpenFarm defaults to the standard Rails upload methods. If you want to set up AWS to work on that process, please proceed.*__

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
 1. Click **Policies**. If this is the first time you have used this part of the interface, there will be an introductory page: if so, click **Get Started**. <br /> ![managedpolicies](https://cloud.githubusercontent.com/assets/4491168/6647578/11059aa8-c98d-11e4-9d21-af065dc303d9.png)
 1. Click **Create Policy**. <br /> ![createpolicy](https://cloud.githubusercontent.com/assets/4491168/6647574/10dd96ac-c98d-11e4-95a5-50f615571bbb.png)
 1. Select **Create Your Own Policy**. <br /> ![createyourownpolicy](https://cloud.githubusercontent.com/assets/4491168/6647575/10eed1f6-c98d-11e4-89e2-5c397980665b.png)
 1. For **Policy Name** enter &ldquo;Client&rdquo;; for **Policy Document** enter the following (but replace `YOUR_NAME_HERE` with your name):<blockquote><pre>
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": \["s3:PutObject", "s3:PutObjectAcl"\],
      "Resource": "arn:aws:s3:::YOUR_NAME_HERE/temp/*"
    }
  ]
}</pre></blockquote> ![iampolicyclient](https://cloud.githubusercontent.com/assets/4491168/6647576/10f10322-c98d-11e4-85c8-4c547e4fe119.png)
 1. Click **Create Policy**.
 1. Again click **Create Policy** and select **Create Your Own Policy**. For **Policy Name** enter &ldquo;Server&rdquo;; for **Policy Document** enter the following (but replace `YOUR_NAME_HERE` with your name):<blockquote><pre>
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
}</blockquote></pre>
 1. Your bucket should be ready to take uploads at this point.
 1. The following steps are suggested (not required) in order to set objects in the `temp/` directory to expire after a day. If you don&#8217;t do this, they will pile up.
   1. Select **Services** > **S3** <br /> ![servicess3](https://cloud.githubusercontent.com/assets/4491168/6647580/111cac5c-c98d-11e4-856b-4ddb700c8e94.png)
   1. In the list of buckets, click on the bucket you created earlier.
   1. Click **Properties** and select **Lifecycle** from the accordion menu. <br /> ![lifecycle](https://cloud.githubusercontent.com/assets/4491168/6647577/10f5215a-c98d-11e4-97e5-c0f4fd58890a.png)
   1. Click **Add Rule**.
   1. Next to **Apply the Rule to:** select **A Prefix** and enter &ldquo;<tt>temp/</tt>&rdquo; in the input box. Click **Configure Rule &gt;** <br /> ![applytheruleto](https://cloud.githubusercontent.com/assets/4491168/6647573/10d985f8-c98d-11e4-922b-383441108bde.png)
   1. From the **Action on Objects** drop-down menu select **Permanently Delete Only**; set the **Permanently Delete** input setting to &ldquo;<tt>1</tt>&rdquo; **days after the object's creation date.** Click **Review &gt;** <br /> ![permanentlydelete](https://cloud.githubusercontent.com/assets/4491168/6647579/11095206-c98d-11e4-8060-74baac526b80.png)
   1. Review your rule and name it if you want to (it will be named &ldquo;Rule for: temp/&rdquo; by default), then click **Create and Activate Rule**.
 1. Raise an issue if this doesn&#8217;t work.

Note that it might take some time for your bucket's name to be properly propagated through DNS. In the mean time you might get 307 redirect preflight error messages.