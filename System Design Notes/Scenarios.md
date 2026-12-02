
### 1. High-Throughput Asynchronous Event & Notification Pipeline

A platform ingests up to 50,000 webhook or user events per second during traffic spikes and fans them out to downstream consumers (analytics storage, audit logs, and email/push notifications). Downstream consumers occasionally experience latency spikes or transient errors.

#### Thoughts

So platform taking 50k user events per second. --> So with so many requests we need a way to stop spam so our backend is not overloaded. We also need a way of making the traffic we receive secure. --> API Gateway or ALB with SSL/TLS Termination. 
Events distributed to consumers downstream --> SNS + SQS? 

#### ANS

First of all, make sure site is SSL/TLS Certified - Route53 and ACM i suppose. This already makes sure traffic is HTTPS. 

Here we have the choice of using an API Gateway or a ALB. ALB is cheaper and is more focused on distribution of HTTP traffic to target groups. API Gateway is more 'integrated' meaning there is JWT authorisers, per-route api management and other API Specific features. here since there are alot of requests per second, i would opt for ALB as it would be cheaper. Then this would land on our ECS Fargate task - Data processing is done here as needed and Analytics, Audit logs and notifications are all events produced by the ECS Task. --> Thus we would have another SQS set up - one for each stream. So Analytics would be published to S3 and so wil audit log. and email push notification will be done by a lambda function ( can use eventbridge for this maybe? idk)
