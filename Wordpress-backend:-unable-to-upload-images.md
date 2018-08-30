Our images get uploaded to Amazon S3 using a plugin, but first they are made smaller by a plugin called EWWW.

* If the problem is intermittent, just try again or have someone else upload the image
* If NO images can be uploaded (site hangs or all images are broken), there may be a problem with one of the plugins - disable EWWW under "Plugins > Installed Plugins" and try again. EWWW is a "nice to have" but not critical.
* If images show for you, but then others can't see them, it is likely they didn't get uploaded to Amazon S3. Under Media > Library, click the image and look for File URL on the right side. If it doesn't contain s3.amazonaws.com then this is the problem. Check to make sure "WP Offload S3 Lite" is active under Plugins>Installed Plugins. If it is, there may be a temporary issue with S3 - try re-uploading the image.

Note to tech team - we use S3 to upload images (check that all is well with S3) and we use IMGIX to render images on the front end.  Ensure that IMGIX is up ( [https://status.imgix.com/](https://status.imgix.com/ ) )