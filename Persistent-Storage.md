We are utilizing three forms of storage.

MySQL - This is stored on an AWS <a href="https://us-west-2.console.aws.amazon.com/rds/home?region=us-west-2#dbinstance:id=dev">RDS</a> instance. We use this for all long term persistent data, such as inventory, runs, user data, etc.

S3 - We are using AWS hosted <a href="https://console.aws.amazon.com/s3/home?region=us-west-2">S3</a> buckets:
<ul>
<li>docker.thisisimp.com - Used to store docker images</li>
<li>setup.thisisimp.com - Used to store setup scripts, credentials, and cloudformation templates</li>
<li>logs.thisisimp.com - Used to store the dev/prod logs long term, Papertrail only allows us to see the last 7 days, this allows digging back further</li>
<li>redis.thisisimp.com - Used to store Redis snapshots</li>
</ul> 

Redis - We are using an AWS <a href="https://us-west-2.console.aws.amazon.com/elasticache/home?region=us-west-2#cache-cluster:id=imp">Elasticache</a> instance to store session data (Any front end state objects, authentication credentials, etc.) This is storage that should be semi-persistent, usually not lasting more than a day.