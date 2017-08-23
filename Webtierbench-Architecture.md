## General View

**Webtierbench** is a framework that is able to perform the following operations: 

* Deploy different workloads on multiple (physical / virtual) machines
* Run the workloads
* Measure the performance of each workload and centralize the performance data


Currently, we support only 2 workloads: **Django** and **Wordpress** and also we support only _single node deployment_.

## Django Workload

The Django workload is based on [this](https://github.com/Instagram/django-workload) repository and it consists of 4 different services:
* [Memcached](https://memcached.org/)
* [Cassandra](http://cassandra.apache.org/)
* [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/)
* [Siege](https://www.joedog.org/siege-home/)

There is a dependency between those services, in the way that they need to be **run** exactly in this order: memcached, cassandra, uwsgi, siege. Also, uwsgi communicates with cassandra through the port 9042 (which is the default communication port for cassandra), so before uwsgi starts, the port 9042 needs to be open, otherwise uwsgi will throw an error saying that it cannot connect to cassandra.

Similarly, siege communicates with uwsgi on the port 8000 so it needs to make sure that this port is open before it starts to launch the requests.
<p align="center">
  <img width="460" height="300" src="https://image.ibb.co/c15wnQ/webtierbench_architecture.png">
</p>