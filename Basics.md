The IMP architecture is built on AWS (Amazon Web Services), which is a collection of tools for running virtual machines within the Amazon network (cloud) and serving them to end users. For our purposes we use the following AWS services:

<ul>
<li><a href="http://aws.amazon.com/ec2/">EC2</a> (Elastic Compute Cloud)</li>
<li><a href="http://aws.amazon.com/ecs/">ECS</a> (EC2 Container Service)</li>
<li><a href="http://aws.amazon.com/rds/">RDS</a> (Relational Database Service)</li>
<li><a href="http://aws.amazon.com/elasticache/">Elasticache</a> (Redis Hosting)</li>
<li><a href="http://aws.amazon.com/elasticloadbalancing/">ELB</a> (Elastic Load Balacer)</li>
<li><a href="http://aws.amazon.com/route53/">Route 53</a> (DNS Hosting)</li>
<li><a href="http://aws.amazon.com/cloudformation/">Cloudformation</a> (Automated Virtual Machine Creator)</li>
<li><a href="http://aws.amazon.com/s3/">S3</a> (Persistent File Storage)</li>
<li><a href="http://aws.amazon.com/iam/">IAM</a> (Identity and Access Management)</li>
</ul>

We also use <a href="https://www.docker.com/">Docker</a> containers in order to deploy our development and production environments

We run two Cloudformation scripts, one to host the actual sites, one to host the services that support those sites. We call these two categories: Sites and Services.

<a href="https://github.com/johnschroeder/team-c-front-end/wiki/Sites">Sites</a> contains:
<ul>
<li><a href="http://dev.thisisimp.com">dev.thisisimp.com</a> - Used for testing code in a development environment before deploying to prod</li>
<li><a href="https://www.thisisimp.com">www.thisisimp.com</a> - The production website where users can interact with the tools</li>
</ul>

<a href="https://github.com/johnschroeder/team-c-front-end/wiki/Services">Services</a> contains:
<ul>
<li><a href="http://docker.thisisimp.com">docker.thisisimp.com</a> - The place where we host our docker containers</li>
<li><a href="https://npm.thisisimp.com">npm.thisisimp.com</a> - Our private <a href="https://www.npmjs.com/">Node Package Manager</a> registry hosted by <a href="https://github.com/rlidwka/sinopia">Sinopia</a></li>
<li><a href="http://deploy.thisisimp.com">deploy.thisisimp.com</a> - A small API for automatically building and deploying our dev and test environments</li>
</ul>

We also employ <a href="https://github.com/gliderlabs/logspout">logspout</a> in order to export all of the Sites server logs to our <a href="https://papertrailapp.com/groups/1566514/events">Papertrail</a> account.

<a href="https://github.com/johnschroeder/team-c-front-end/wiki/Persistent-Storage">Persistent Storage</a>:
<ul>
<li>MySQL - Text storage</li>
<li>S3 - File storage</li>
<li>Redis - Session storage</li>
</ul>

Recommended next step: <a href="https://github.com/johnschroeder/team-c-front-end/wiki/Build-Process">Build Process</a>