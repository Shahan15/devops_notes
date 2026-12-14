
Kubernetes services are like the connectors in your application - it makes sure everything that needs to talk CAN talk. e.g. Internal Pods or External resources. 

***Note: Services is a resource*** 

For example - you have groups of pods. One running the DB, another Frontend and another Backend. 

![[Screenshot 2026-10-27 at 21.59.23.png|383]]

How can services identify pods? --> Via labels. 

Different types of Services: 
- Cluster IPs - gives you a stable internal IP that your pods can use to talk to each other 
- Node Port - Exposes your service on a specific port on each node in your cluster. Simple way to make sure a service is accessible from outside cluster 
- LBs 


##### Cluster IP 

When you create a service with Cluster IP Kubernetes gives it a unique internal IP address called the Cluster IP 
- This is only reachable within the cluster. So if you need pods to communicate with each other but not be exposed to the outside world - use Cluster IP


##### Node Ports 

These builds upon Cluster IP and exposes your application to external traffic outside the cluster. It opens a Static port across every single worker node's IP address. Its also used when you don't need the full power of a load balancer

|**Port Field**|**YAML Key**|**What It Is**|**Who Uses It**|
|---|---|---|---|
|**NodePort**|`nodePort`|The external port opened on every cluster node (Range: `30000-32767`).|External clients communicating with the cluster.|
|**Service Port**|`port`|The internal virtual IP port exposed by the Service object within the cluster.|Internal pods or services trying to reach this service.|
|**Target Port**|`targetPort`|The actual port your container/application inside the Pod is listening on.|The application container running inside the Pod.|

So **Target port** is the port your actual application is listening to INSIDE the container. 

Service port is the internal virtual port for the Kubernetes Service itself. Inside the cluser Pods don't directly talk to each other. They talk to the Service internal IP address at this Service Port. 

Node port is a port on the outside of the physical (or virtual) machine RUNNING your cluster. 
	 here i was thinking why is it called Node Port? why not ClusterPort? because this is essentially the port of the Cluster our Nodes are running on? right? --> The reason is because a cluster is just a group of Nodes. NodePort exposes a port on EVERY SINGLE Node.  

Traffic has to hit a specific node. 


> [!NOTE] >  A Node is literally just a EC2 Instance or VM. It is NOT the Container or our App

Our container/app lives in a POD - which is a collection of containers.

So this is how traffic flows: 

$$\text{User Browser} \longrightarrow \text{Node IP} \mathbf{:30080} \text{ (NodePort)} \longrightarrow \text{Service IP} \mathbf{:80}\longrightarrow $$
$$ \longrightarrow \text{ (Service Port)} \longrightarrow \text{Pod IP} \mathbf{:8080} \text{ (Target Port)}$$

User hits the Node IP + Port. The Nodes `kube-proxy` catches that traffic on the **NodePort**
Then it passes the traffic to the Service's internal address on **Service Port (`80`)**
The Service Load Balances the request and forwards it to the **Container Port (`8080`)**


##### Load balancer 

This is a Service. This automatically provisions an external load balancer from a cloud provider. This will distribute traffic between your Pods. 


##### Cluster IP demo 

![[Screenshot 2026-12-14 at 12.57.40.png|465]]

Key things to recall: 
- Pod - Smallest Unit you can run. This is a wrapper around one or more containers. 
- Service - This is like an ALB. a Kubernetes Service is a networking object that keeps track of which pods are alive right now and forwards traffic to them. 
- ClusterIP - This is a private IP inside the cluster so other pods/services inside the cluster can reach it
- Deployment - this is a manager that keeps your pods in the state you specify it for


we made a .yaml file with the deployment above it and then this Service below. 

then we ran: `kubectl port-forward svc/nginx-svc 8080:80` 
	because nginx-svc is a ClusterIP service, its only reachable within the Kubernetes Cluster. 
	**`LOCAL_PORT:REMOTE_PORT`** (`8080:80`).

8080 is the port you open to listen on locally and then port 80 is where you connect it on the remote kubernetes service.

`kubectl` is listening on your local port **`8080`** and sends that traffic over the tunnel to remote port **`80`** on `nginx-svc`.

If you wrote `80:8080`, `kubectl` would try to bind **local port `80`** on your MacBook and forward it to **remote port `8080`


if we set ClusterIP to 'None' we are creating a **Headless Service** then the service will return the Pods IP address. 

##### ExternalName Services 

A special Service type that maps a Kubernetes DNS name to an external DNS Name 


![[Screenshot 2026-12-14 at 15.28.42.png|398]]![[Screenshot 2026-12-14 at 15.27.54.png|436]]

##### Pods Networking Model - Flat

Every Pod in Kubernetes gets its own IP address and can directly communicate with any other Pod without NAT. --> This is called a ***Flat Networking Model*** 

![[Screenshot 2026-12-14 at 15.31.06.png|484]]