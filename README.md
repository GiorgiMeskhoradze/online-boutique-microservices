# Online Boutique - Microservices

An e-commerce application composed of 11 microservices, originally from [Google Cloud Platform's microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo). All DevOps infrastructure and GCP-specific code have been removed so it can be rebuilt from scratch on any cloud provider.

## Microservices

| Service | Language | Description |
|---------|----------|-------------|
| adservice | Java (Gradle) | Serves text ads based on context |
| cartservice | C# (.NET) | Manages user shopping cart (backed by Redis) |
| checkoutservice | Go | Orchestrates checkout: payment, shipping, email |
| currencyservice | Node.js | Converts currencies using ECB rates |
| emailservice | Python | Sends order confirmation emails |
| frontend | Go | Web UI serving the storefront |
| loadgenerator | Python (Locust) | Generates synthetic traffic for testing |
| paymentservice | Node.js | Processes credit card payments (mock) |
| productcatalogservice | Go | Provides product listing and search |
| recommendationservice | Python | Recommends products based on cart contents |
| shippingservice | Go | Estimates shipping cost and tracks shipments |

## Architecture

```
                         ┌─────────┐
                         │ Frontend│
                         │  (Go)   │
                         └────┬────┘
              ┌───────┬───────┼───────┬────────┐
              │       │       │       │        │
         ┌────▼──┐ ┌──▼───┐ ┌▼────┐ ┌▼─────┐ ┌▼──────────┐
         │ Ad    │ │Cart  │ │Check│ │Recom │ │Product    │
         │Service│ │Svc   │ │ out │ │mend  │ │Catalog    │
         └───────┘ └──┬───┘ └──┬──┘ └──────┘ └───────────┘
                      │     ┌──┼──────┐
                    Redis  ┌▼┐ ┌▼──┐ ┌▼───────┐
                           │$│ │📧 │ │Shipping│
                           │ │ │   │ │        │
                           └─┘ └───┘ └────────┘
                        Payment Email
                        Service Service
```

## Project Structure

```
src/                    # Microservice source code (each with its own Dockerfile)
protos/                 # Shared Protocol Buffer definitions
```

## DevOps (To Be Rebuilt)

The following have been intentionally removed and are ready to be rebuilt:
- CI/CD pipelines
- Kubernetes manifests
- Helm charts
- Terraform infrastructure
- Service mesh configuration
- Container orchestration
