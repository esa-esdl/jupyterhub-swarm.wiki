## Monday, 17.07.18

### Attendees
* Ralf Schönweiler (T-Systems)
* Markus-Georg Hauschild (T-Systems)
* Wei Hong Jin (Huawei)
* Hans Permana

### Discussion points
* **Introduction to ESDL Project by HP**
* **Autoscaling in CCE for Jupyterhub. How does it work?**
  App Manager can be used to govern this. WHJ is not sure if [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler) is used under the hood. He will check with the developer team. WHJ will also try himself to install Jupyterhub on Kubernetes using the instruction [here](http://zero-to-jupyterhub.readthedocs.io/en/latest/setup-jupyterhub.html)
* **The current Kubernetes version in CCE cluster is 1.7. Is there a plan to upgrade it to the newer version?**
  WHJ stated that it would be updated to 1.8 by the end of this year. The use of 1.10 or 1.11 is however possible in two ways: 1) patch the current CCE container with the desired version or 2) use ECS and set up Kubernetes cluster manually. WHJ will come back in a week to provide more information for both approaches
* **Monitoring of ECS is missing information about RAM usage**
  WHJ (and possibly RS) to talk with the technical team and to find more information about this
* **Financial API to check the current usage. Is there such thing?**
  RS: in principle yes, there is a development of this feature, but not sure if it is already released. RS to check with the technical team.

## Monday, 28.05.18

### Attendees
* Hauke Melius (T-Systems)
* Hans Permana
* Norman Fomferra

### Discussion points
* **In Auto Scaling Policy configuration, currently it is possible to configure the trigger condition based on collective condition of all the instances that belong to this policy group. However, in the case of ESDL, to determine the idle instances, it would be useful to set the trigger condition based on individual instance. Is it supported by OTC?**

   HM will talk to his colleague and will respond as soon as he got an answer. Possibly an additional TC is required to discuss about this issue

* **Is it possible to configure the instance spec and the trigger condition of an already created policy?**

   No, create a new policy and delete the old one

* **In which case should Elastic Load Balance be used instead of Auto Scaling?**

   They are usually used together. ELB is used to redirect the incoming request to the right instance (that was already created by Auto Scaling)

* **Request for increased quota of Elastic IP**

   HM has passed on this request to his colleague. Alternatively, it is also possible to use only one IP address to communicate with all other instances internally. This is done with NAT Gateway. More information [here](https://docs.otc.t-systems.com/en-us/usermanual/nat/en-us_topic_0086739762.html)

* **A container cluster has been created with one node. While it seems that it has been created successfully and is running, access to this instance via SSH is not possible**

   HM will find more information about this. Meanwhile, it is also possible to interact with this instance using  [_**kubectl**_ command](https://docs.otc.t-systems.com/en-us/usermanual/cce/en-us_topic_0083223212.html)

* **In OBS Browser, when editing an account, there is an option to use "S3 compatible storage" as Storage Type. When selected, the user is required to enter a Server Address. What is this "S3 compatible storage"?**

   It is basically a feature from OBS Browser to also be able to point to other S3-compatible object storage servers. 

* **Is accessing OBS internally faster than externally?**

   Accessing OBS externally is limited by the internet speed. There is no outbound speed limitation from the platform. At the moment, however, any internal request to OBS is by default routed partially outside the platform. A work is in progress to resolve this issue. HM will send a guideline on how to configure an instance such that a request to OBS does not have to leave the platform. 