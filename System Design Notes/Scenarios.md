
### 1. High-Throughput Asynchronous Event & Notification Pipeline

A platform ingests up to 50,000 webhook or user events per second during traffic spikes and fans them out to downstream consumers (analytics storage, audit logs, and email/push notifications). Downstream consumers occasionally experience latency spikes or transient errors.

##### Thoughts

So platform taking 50k user events per second. 
Events distributed to consumers downstream --> makes me think of SNS. Why? We do not care about the payload just need to push the events to consumers so analytics storage etc 
