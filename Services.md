We host three services on this instance. This server is rarely rebuilt, all of these tools are fairly static.

docker.thisisimp.com - Our local Docker registry. This should only be contacted using the docker service, (docker login -u root -e nick@stevensis.com docker.thisisimp.com). Here we host our prod and dev images for scalable deployment across <a href="https://us-west-2.console.aws.amazon.com/ecs/home?region=us-west-2#/clusters">ECS</a>. All images are s3 backed

npm.thisisimp.com - Our local npm registry. This should be accessed by using the npm command line tool (npm config set registry npm.thisisimp.com). We can house our own node modules here for use in the project. 
<br>NOTE: This is currently not working until we come up with a persistent storage mechanism for it. Options include s3 backing if <a href="https://github.com/rlidwka/sinopia/issues/205">Sinopia allows modular storage</a>, or if we are able to get into the preview for <a href="http://aws.amazon.com/efs/">Elastic File System</a>. If neither of these happen we will have to create the means to manually mount the EC2 volume each time this server reboots (which is not a great long term solution).

deploy.thisisimp.com - A small <a href="https://github.com/johnschroeder/team-c-deploy-api">api</a> with the ability to build and deploy dev and prod instances. We are currently using obfuscated routes for this as a safety measure, but the whole API will be done away with before we release the final tool, and instructions for how to manually build and deploy will be added to this wiki.
