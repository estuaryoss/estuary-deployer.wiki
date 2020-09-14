# Estuary deployer

## Docker 

Service supports deployment of agent and discovery with or without automatic eureka registration, using the eureka information stored into deployer.  
The containers deployed with the templates presented bellow will be connected to the deployer's default startup net, and accessed through it. After user deployed a complete docker-compose environment, then he needs to connect the wanted container to the deployer's net. All information found between **{{...}}** will be swapped with the info which exists already in deployer's environment using jinja2 templating.    
Although the principle of docker-compose segregated envs might seem violated partially, it's a good compromise to have access to the agent(s)/discovery(s) which manages the **test framework (using the agent)** and execute actions like test start/test run/get test results.

A comprehensive picture with 2 complete docker-compose envs can be found bellow, where the only container connected to the deployer's net is the one needed to control the **test framework**. The others remain segregated:

![image](https://user-images.githubusercontent.com/43060213/75156501-ee7a9a80-571a-11ea-831f-27fa8fb87991.png)


Steps to deploy and interact with the environment:
1. deploy your complete docker-compose environment: _/docker/deployments_
2. Connect the container which you want to access it to the deployer's net: _/docker/deployments/network/<compose_id>?service=<docker_compose_service_name>_    
E.g http://192.168.100.12:8083/docker/deployments/network/198c822bc9c3378f?service=agent
3. Call your endpoints through the deployer: _/docker/container/<compose_id>/<your_original_uri>?port=<your_container_port>_  
E.g. http://192.168.100.12:8083/docker/container/198c822bc9c3378f/ping?service=agent&port=8080  

**! Note:** Default service name is: _container_. Default port is _8080_. Override these through query params: service & port.
```
version: '3.7'
services:
  container:
    image: dinutac/estuary-agent:latest
    #    entrypoint: tail -f /etc/alpine-release
    #    entrypoint: bash -c "/home/dev/scripts/wait-for-it.sh -t 20 eureka-server:8080 -- echo \"eureka running\" && sleep 10 && python3 /home/dev/scripts/main_flask.py"
    environment:
      limit: 'sky' #example env var inserted. you can read it with environ('limit') in your jinja2 template
      EUREKA_SERVER: "{{eureka_server}}"
      APP_IP_PORT: "{{app_ip_port}}/docker/container/{{deployment_id}}"
    expose:
      - "8080"
```