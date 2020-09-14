Starting with version 4.0.0 the **main-linux** executable can be deployed on VMs or used in docker containers.

Enable the necessary env vars from readme.md
The executable will run also without any of them and will start using the docker as main deployment tool.

## Docker 
If you use the executable on VM:
- you can deploy any docker-compose but you won't have access in that env.  
- you can't use the /containernetconnect feature, because you can't bind an executable started on host to a docker network found in docker world (although it might be possible using docker host net).

If you use the executable as service embedded in a docker image:
- your container startup will get as argument a docker network: E.g. estuarydeployer_default  (**deployer keyword must be in name**)  
- can deploy any docker-compose and you will have access in that env by using the endpoint /containernetconnect
- the deployer's net will be preserved when automatic schedulers will delete unused networks.