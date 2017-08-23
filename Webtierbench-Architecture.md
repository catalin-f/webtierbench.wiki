## General View

**Webtierbench** is a framework that is able to perform the following operations: 

* Deploy different workloads on multiple (physical / virtual) machines
* Run the workloads
* Measure the performance of each workload and centralize the performance data


Currently, we support only 2 workloads: **Django** and **Wordpress** and also we support only _single node deployment_.

### Django Workload

The Django workload is based on [this](https://github.com/Instagram/django-workload) repository and it consists of 4 different services:
* [Memcached](https://memcached.org/)
* [Cassandra](http://cassandra.apache.org/)
* [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/)
* [Siege](https://www.joedog.org/siege-home/)

There is a dependency between those services, in the way that they need to be **run** exactly in this order: memcached, cassandra, uwsgi, siege. Also, uwsgi communicates with cassandra through the port 9042 (which is the default communication port for cassandra), so before uwsgi starts, the port 9042 needs to be open, otherwise uwsgi will throw an error saying that it cannot connect to cassandra.

Similarly, siege communicates with uwsgi on the port 8000 so it needs to make sure that this port is open before it starts to launch the requests.

This is the top level diagram of the services and the links between them:

<p align="center">
  <img src="https://image.ibb.co/h2E0E5/services_connection.png">
</p>

### Deployment scripts structure

There is a central script, named **deploy**, that actually creates the deployment setup of a specified workload. This script requires a parameter that can be supplied by **-s** or **--s** option. This parameter is the name of a JSON script that defines the actual workload setup. There are 2 setup files for the django workload (they are located in the /samples directory): **django_single_node.json** and **django_docker_single_node.json**.

The deploy script creates the necessary deployment data and stores it in 2 files: .deployment.json and .deployment.pickle. Those files are used by the run script. 

<p align="center">
  <img src="https://image.ibb.co/c15wnQ/webtierbench_architecture.png">
</p>

### Run script diagram

<p align="center">
  <img src="https://image.ibb.co/c9Bi1k/run_architecture_1.png">
</p>