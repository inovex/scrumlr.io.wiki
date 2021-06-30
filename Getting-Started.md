# Getting Started

## Prerequisites 

- Node.js
- Yarn - package manager
- Docker
- (Optional) Minikube
- (Optional) kubectl 

## Run Locally

Clone the project and head to the project directory
```bash
$ cd scrumlr.io
```

### Frontend (React Application)

Install dependencies
```bash
$ yarn install
```

Start the server
```bash
$ yarn start
```

After running `yarn start`, React will compile and build your application. It will start a local server at [localhost:3000](http://localhost:3000).

### Backend (Parse Server + Database)

#### Minikube

1. **Use the Docker daemon for minikube**

    To make sure our local docker-built images are used for our minikube deployments. 

    ```bash
    $ eval $(minikube docker-env)
    ```
    Important note: You have to run eval $(minikube docker-env) on each terminal you want to use, since it only sets the environment variables for the current shell session.

2. **Start your cluster**

    ```bash
    $ minikube start
    ```

    Optional: You can increase the available cpu cores and memory size in docker-desktop. The allocated resources can then also be used for minikube (e.g. 4 cpu cores and 8GB of ram):
    ```bash
    $ minikube start --cpus 4 --memory 7962
    ``` 

3. **Create Nginx Ingress Controller**

    ```bash
    $ kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.47.0/deploy/static/provider/cloud/deploy.yaml
    ```

4. **Run our deployment script**

    The build script will automatically search for all needed docker images, build them if they're missing and the deployment script will deploy all kubernetes resources afterwards.
    ```bash
    $ cd deployment
    $ sh build.sh
    $ sh deploy.sh
    ```

5. **Create a minikube tunnel**

    The minikube tunnel is needed so that our Ingress can be reached on `127.0.0.1`.
    ```bash
    $ minikube tunnel
    ```

#### Docker-Desktop

On MacOS and Windows machines you could also use the Docker Desktop application as Kubernetes context. 

1. **Enable Kubernetes**

    To enable Kubernetes support and install a standalone instance of Kubernetes running as a Docker container, go to `Docker Desktop > Preferences > Kubernetes` and then click `Enable Kubernetes`.

2. **Make sure to use the correct Kubernetes context**

    Ensure that the context is pointing to `docker-desktop`. 

    ```bash
    $ kubectl config get-contexts
    $ kubectl config use-context docker-desktop
    ```

3. **Create Nginx Ingress Controller**

    ```bash
    $ kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.47.0/deploy/static/provider/cloud/deploy.yaml
    ```

4. **Run our build & deployment script**

    The build script will automatically search for all needed docker images, build them if they're missing and the deployment script will deploy all kubernetes resources afterwards.
    ```bash
    $ cd deployment
    $ sh build.sh
    $ sh deploy.sh
    ```


