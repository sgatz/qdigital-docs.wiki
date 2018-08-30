This is generally a problem with Wordpress's CRON mechanism.  It relies on logged in (or non-cached) traffic to work, and if there's not enough, it may misfire.  If a post is missed, it's best to just repbulish it manually and notify Scott or the tech team. 

For the tech team, we use cron-job.org to hit the wp-cron.php endpoint every two minutes to help with this issue.  Potentially check to ensure this cron is still running.

