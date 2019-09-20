## Steps to replicate Tensorflow Serving memory build-up issue

### 1. Start a Tensorflow Serving pod with a YOLO model
[**Kubernetes spec**](https://github.com/edgeca/cloud/tree/master/tfserving/yolo/k8-tfserving-yolo-1.14.0.yml)

Command to run: `kubectl apply -f k8-tfserving-yolo-1.14.0.yml`

This is where we observe the memory usage and notice a memory build up when a single model is continuously subjected to concurrent requests for a long period of time.

The Dockerfile for this container is present [here](https://github.com/edgeca/cloud/tree/master/tfserving/yolo/tfserving-yolo-1.14.0.Dockerfile).

_(Optional)_

_There's also a utility script present in the container which logs the CPU and memory usage of the Tensorflow Serving process and stores it to a CSV file in the `/tfs-logs` directory inside the container._

[_Kubernetes spec to run Tensorflow Serving with monitoring_](https://github.com/edgeca/cloud/tree/master/tfserving/yolo/k8-tfserving-yolo-1.14.0-monitor.yaml)

_Command to run: `kubectl apply -f k8-tfserving-yolo-1.14.0-monitor.yaml`_

### 2. Start a Gunicorn server to expose an endpoint for predicting images using Tensorflow Serving

This is the client that makes gRPC calls to Tensorflow Serving.

[**Kubernetes spec**](https://github.com/edgeca/cloud/tree/master/tfserving/yolo-api/k8-tfserving-yolo-api.yml)

Command to run: `kubectl apply -f k8-tfserving-yolo-api.yml`

The Dockerfile for this container is present [here](https://github.com/edgeca/cloud/tree/master/tfserving/yolo-api/tfserving-yolo-api.Dockerfile).

### 3. Run a Python script to send concurrent requests to the server

[**Kubernetes spec**](https://github.com/edgeca/cloud/tree/master/tfserving/yolo-client/k8-tfserving-yolo-apiclient.yml)

Command to run: `kubectl apply -f k8-tfserving-yolo-apiclient.yml`

The Dockerfile for this container is present [here](https://github.com/edgeca/cloud/tree/master/tfserving/yolo-client/tfserving-yolo-client.Dockerfile).
