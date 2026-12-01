Final Project-01-MindTrack

MindTrack final project document. The project is an end-to-end DevOps deployment of a React application: GitHub → Docker → ECR/Docker Hub → EKS → CodeBuild → CodePipeline → CloudWatch.

We will implement the project step by step, starting from cloning the source code and ending with application deployment, automated pipeline execution, and CloudWatch monitoring.

Stage 1 – Clone the GitHub repository

Open Git Bash, Ubuntu terminal, or your Linux EC2 terminal.

Stage 2 – Create Dockerfile

We will use Nginx to serve the compiled React application.

The application must be accessible on port 3000.

Create a file named "Dockerfile" in the repository root.

This configuration:
- Starts Nginx on port 3000.
- Serves the application from the dist directory.
- Supports React client-side routing.

Stage 3 – Build and test Docker image

Check Docker installation:
docker --version

Build the image:
docker build -t brain-tasks-app:v2 .

Run the container:
docker run -d \
  --name brain-tasks-container \
  -p 3000:80 \
  brain-tasks-app:v1

If you are running Docker on EC2, use:
Open the browser:
http://http://13.234.29.82:3000/

Stage 4 – Create Docker Hub repository (Public/Private)

Open Docker Hub -> Sign in or create an account -> Select Repositories -> Click Create repository -> Repository name: brain-tasks-app -> Select Public or Private according to your requirement -> Click Create.

Tag your image:
docker tag brain-tasks-app:v2 georgestephenms/brain-tasks-app:v2

Push the image:
docker push georgestephenms/brain-tasks-app:v2

Stage 5 – Create AWS EKS cluster
Install below Prerequisites for create AWS EKS Cluster
- AWS account with permission to create EKS resources.
- AWS CLI installed.
- kubectl installed.
- eksctl installed.

Stage 6 – Create Kubernetes deployment and service YAML files

deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: brain-tasks-app
  labels:
    app: brain-tasks-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: brain-tasks-app
  template:
    metadata:
      labels:
        app: brain-tasks-app
    spec:
      containers:
        - name: webserver
          image: 755606277751/webserver1:latest
          ports:
            - containerPort: 3000

service.yaml
apiVersion: v1
kind: Service
metadata:
  name: brain-tasks-service
spec:
  type: LoadBalancer
  selector:
    app: brain-tasks-app
  ports:
    - protocol: TCP
    - port: 80
      targetPort: 3000
	  
Stage 7 – Configure CodeBuild
We will configure CodeBuild to:
1. Download source code from GitHub through CodePipeline.
2. Build the Docker image.
3. Push the Docker image to Docker Hub.
4. Prepare Kubernetes deployment manifests.
Create buildspec.yml

Stage 8 – use AWS console to Configure CodePipeline 

Important IAM configuration

The CodePipeline role needs permission to perform the EKS deployment action, and its IAM role must be granted the appropriate Kubernetes access through an EKS access entry.

Stage 10 – CloudWatch monitoring

CodeBuild logs
1. Open CloudWatch.
2. Select Log groups.
3. Find the CodeBuild log group.

Help us to monitoring logs
