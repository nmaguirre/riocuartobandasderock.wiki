
In this wiki we will leave instructions for developers.

# Acceptance Tests

The infrastructure to capture and run acceptance tests on the server is relatively complex. The approach is based on the tutorial found in

https://sparktutorials.github.io/2015/09/27/spark-testing-functional.html

The set up includes:
* Docker for running a database manager inside a container
* Cucumber (on Ruby) for running acceptance tests
* Various shell scripts for launching the application, the database server, establishing the connections, etc.

Please make sure that you have all necessary tools to run the scripts corresponding to your architecture. Currently, three architectures for development are supported, namely:
* Mac OS X + Docker
* Linux + Docker
* Linux no Docker (running postgres natively on the host)
 