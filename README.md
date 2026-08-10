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

**Step 2 **— Install Docker and Docker-compose

