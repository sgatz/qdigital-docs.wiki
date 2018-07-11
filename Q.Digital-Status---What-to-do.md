When you are experiencing issues with one of our sites, here are some pointers to help you narrow down the problem.

## Site is down or sluggish
**[Check the status page](https://status.q.digital)**
 * If any circles are red, there is a specific problem, immediately let the emergency contact know.  
 * Red on "reachable" means the server is completely down
 * Red only on "full page served" means something is preventing the page from loading correctly, but the server is up.
 * All green circles means the server is up and functioning properly, but something must be wrong with the HTML/CSS that is preventing the site from showing properly, let the emergency contact know that.

## Wordpress backend: unable to upload images
Our images get uploaded to Amazon S3 using a plugin, but first they are made smaller by a plugin called EWWW.  
* If the problem is intermittent, just try again or have someone else upload the image
* If **NO** images can be uploaded (site hangs or all images are broken), there may be a problem with one of the plugins - disable EWWW under "Plugins > Installed Plugins" and try again.  EWWW is a "nice to have" but not critical.
* If images show for you, but then others can't see them, it is likely they didn't get uploaded to Amazon S3. Under Media > Library, click the image and look for  **File URL** on the right side.  If it doesn't contain s3.amazonaws.com  then this is the problem.  Check to make sure "WP Offload S3 Lite" is active under Plugins>Installed Plugins.  If it is, there may be a temporary issue with S3 - try re-uploading the image.

