# Payment Gateway & Processor - DevOps Take-Home

## 1. Overview

This project deploys two containerized payment microservices on Kubernetes.

- Payment Gateway: accepts payment requests and forwards them to the processor.
- Payment Processor: authenticates requests and returns payment approval or decline decisions.

## 2. Architecture

Client
  |
  v
Payment Gateway (2 replicas)
  |
  | Internal Kubernetes Service
  v
Payment Processor (2 replicas)

Both services expose:
- /healthz - liveness check
- /readyz - readiness check
- /metrics - Prometheus-compatible metrics

## 3. Technologies

- Docker
- Kubernetes
- Kind
- kubectl
- PowerShell
- Prometheus-compatible application metrics

## 4. Prerequisites

Install:
- Docker Desktop
- kubectl
- Kind
- Git

## 5. Create the Kubernetes cluster

kind create cluster --name payment-cluster

kubectl create namespace payment-system

## 6. Configure the application secret

Create a local development secret. Use the same token for both services.

kubectl create secret generic payment-secrets --namespace payment-system --from-literal=SERVICE_TOKEN='REPLACE_WITH_LOCAL_DEV_TOKEN'

Do not commit real credentials or production secrets to Git.

## 7. Load the Docker images into Kind

docker pull rajatg/payment-gateway:1.0.0
docker pull rajatg/payment-processor:1.0.0

kind load docker-image rajatg/payment-gateway:1.0.0 --name payment-cluster
kind load docker-image rajatg/payment-processor:1.0.0 --name payment-cluster

## 8. Deploy the services

kubectl apply -f k8s/processor-deployment.yaml
kubectl apply -f k8s/processor-service.yaml

kubectl apply -f k8s/gateway-deployment.yaml
kubectl apply -f k8s/gateway-service.yaml

Verify:

kubectl get pods -n payment-system
kubectl get deployments -n payment-system
kubectl get services -n payment-system

## 9. Access the Payment Gateway

kubectl port-forward svc/payment-gateway 8080:8080 -n payment-system

The Gateway is available at:

http://localhost:8080

## 10. Test payment processing

Example PowerShell request:

$body = @{
    amount = 100.50
    currency = "INR"
    payer = "acc-1"
    payee = "acc-2"
    reference = "inv-42"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:8080/pay" -Method Post -ContentType "application/json" -Body $body

## 11. Monitoring and health checks

Gateway:
- http://localhost:8080/healthz
- http://localhost:8080/readyz
- http://localhost:8080/metrics

Processor can be accessed using:

kubectl port-forward svc/payment-processor 8081:8080 -n payment-system

Then:
- http://localhost:8081/healthz
- http://localhost:8081/readyz
- http://localhost:8081/metrics

## 12. Configuration

The deployments configure:
- Two replicas per service
- CPU and memory requests and limits
- Startup, liveness and readiness probes
- Non-root container execution
- Disabled privilege escalation
- Dropped Linux capabilities
- Kubernetes Secret-based service authentication

The Gateway uses the internal Processor URL:

http://payment-processor:8080

## 13. Failure testing

The Processor supports configurable failure injection through environment variables.

Examples:

kubectl set env deployment/payment-processor FAILURE_RATE=1 -n payment-system

Restore normal operation:

kubectl set env deployment/payment-processor FAILURE_RATE=0 LATENCY_MS=0 -n payment-system

Verify recovery:

kubectl rollout status deployment/payment-processor -n payment-system

## 14. Troubleshooting

Check pods:

kubectl get pods -n payment-system

Check deployments:

kubectl get deployments -n payment-system

Check services:

kubectl get services -n payment-system

View Gateway logs:

kubectl logs deployment/payment-gateway -n payment-system

View Processor logs:

kubectl logs deployment/payment-processor -n payment-system

Describe a pod:

kubectl describe pod <pod-name> -n payment-system

## 15. Cleanup

kubectl delete namespace payment-system
kind delete cluster --name payment-cluster

## 16. Validation performed

The following scenarios were tested:

- Successful payment approval
- Payment decline above configured threshold
- Invalid payment amount returning HTTP 422
- Processor failure returning HTTP 502
- Recovery after disabling failure injection
- Kubernetes readiness and liveness checks
- Prometheus-compatible metrics endpoints
- Gateway-to-Processor internal communication

## 17. Repository structure

payment-platform/
|
|-- k8s/
|   |-- gateway-deployment.yaml
|   |-- gateway-service.yaml
|   |-- processor-deployment.yaml
|   |-- processor-service.yaml
|
|-- docs/
|-- monitoring/
|-- README.md
|-- .gitignore

