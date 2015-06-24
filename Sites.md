The development and production sites are hosted on an <a href="https://us-west-2.console.aws.amazon.com/ecs/home?region=us-west-2#/clusters">ECS cluster</a>. This allows us to build a virtual machine using a docker container, then deploy that container over as many nodes as we need to scale for usage. We can use as many EC2 instances as we need (and scale up or down based on usage) with an <a href="https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#LoadBalancers:">Elastic Load Balancer</a> to route requests to the containers as needed.

Environments are separated into:
<ul>
<li>dev.thisisimp.com - For development, able to be broken and debugged during shared development without affecting end users.</li>
<li>www.thisisimp.com - The production environment for use by StevensIS.</li>
</ul>

Each environment has two applications:
<ul>
<li><a href="https://github.com/johnschroeder/team-c-front-end">Frontend</a> - (https://www.thisisimp.com/) which is the front end UI</li>
<li><a href="https://github.com/johnschroeder/team-c-deploy-api">API</a> - (https://www.thisisimp.com/api/) which hosts all of the routes the front end uses. Having the API allows us not only to separate concerns, but also allows for future automation of tasks by using these routes directly.</li>
</ul>