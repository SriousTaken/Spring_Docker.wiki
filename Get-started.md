To install:
* [Docker](https://www.docker.com/get-started)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)
* [Helm Client](https://docs.helm.sh/using_helm/#installing-helm): Run _./get_helm.sh_.
* Optional: [SpringToolSuite](https://spring.io/tools/sts) as IDE

Commands/ Scripts (from the Spring_Docker directory)

* Start Minikube by running _./start_minikube.sh_.
* Create the jars of all Spring web applications by running _./create_jars.sh_.
* Start Helm Server by running _./start_helm.sh_.
* Start MongoDB by running ._start_helm_apps.sh_.
* Start all Spring web applications by running _./start_all.sh_.
* Open them by running _./open_all.sh_.
* Close them by running _./clean_all.sh_.
* Close Minikube by running _./close_minikube.sh_.

For a specific Spring web application use the _create_jar.sh_, _start_docker.sh_ or _clean_docker.sh_ scripts in its directory.