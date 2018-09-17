To install:
* [Docker](https://www.docker.com/get-started)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)
* Optional: [SpringToolSuite](https://spring.io/tools/sts) as IDE

Commands (from the _SpringDocker_ directory)
* To start Minikube run _./start_minikube.sh_. 
* To start and stop all Spring web applications run _./start_all.sh_ or _./clean_all.sh_.
* To start and stop a specific Spring web application use the _start_spring{X}_docker.sh or _clean_spring{X}_docker.sh scripts in the directories named _Docker{X}_. 
* When changing source code of the Spring web applications run ./create_jars.sh before starting them. 


Commands (from the Spring_Docker directory)

* Start Minikube by running _./start_minikube.sh_.
* Create the jars of all Spring web applications by running _./create_jars.sh_.
* Start all Spring web applications by running _./start_all.sh_.
* Open them by running _./open_all.sh_.
* Close them by running _./clean_all.sh_.

For a specific Spring web application use the _create_jar.sh_, _start_docker.sh or _clean_docker.sh scripts in its directory.