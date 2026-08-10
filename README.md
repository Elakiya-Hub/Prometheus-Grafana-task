# Prometheus-Grafana-task
This is a repo created for practice in Prometheus and grafana 

For this demo we need 
    prometheus, 
    Grafana and 
    Node Exporter to be installed in Ec2 Instance 
so We can use docker compose to build these as a container
**Step 1** — Create an Ubuntu EC2 with the Security Group as follows:

    Type	            Port	
SSH	                  22	
Custom TCP	          3000	
Custom TCP	          9090	
Custom TCP	          9100	
**Step 2**— Install Docker and Docker-compose
**Step 3**- Then create the prometheus.yml and docker-compose.yml files
**Step 4**- Now create the containers by running the command docker-compose up
**Step 5**- we can check the container status by docker ps -a
**Step 6**- Now we can ope the prometheus and grafana dashboad by using the ip addresses
**Step 7**-Finally stop the running containers and delete the containers by docker copmose down.


