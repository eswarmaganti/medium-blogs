# Kubernetes Operators Explained (PART 1): From Concepts to Building a Custom Operator

## The Introduction
Kubernetes makes it easy to deploy and manage applications using built-in resources such as `Deployments`, `Services`, and `StatefulSets`. However, when applications become more complex, managing them often involves additional operational tasks like scaling, upgrades, recovery, or health management.

In many cases, engineers handle these tasks manually or through scripts and automation tools. But what if Kubernetes could manage these operational tasks automatically?

This is where Kubernetes Operators come in.

> Operators extend Kubernetes capabilities by automating application-specific operations. They continuously monitor the cluster and ensure applications remain in the desired state without requiring constant manual intervention.

In this article, we will understand the basics of Kubernetes Operators, why they are needed, and explore core concepts such as Custom Resources (CRs), CustomResourceDefinitions (CRDs), controllers, and the reconciliation loop.

We will also look at the project structure of the operator that we will build in the next part of this series.

## What is a kubernetes operator?
A Kubernetes Operator is a software extension that extends Kubernetes capabilities to manage complex applications automatically. It uses Kubernetes APIs and custom resources to package, deploy, monitor, and manage applications without manual intervention.

In simple terms, operators bring application-specific operational knowledge into Kubernetes. Instead of engineers manually handling deployments, upgrades, scaling, or recovery, operators continuously monitor the application state and automatically take corrective actions to maintain the desired state.

Operators achieve this by using Custom Resources (CRs) and controllers, allowing Kubernetes behavior to be extended without modifying Kubernetes core code.

## What is a CustomResource & CustomResourceDefinition in kubernetes?
Kubernetes comes with built-in resources such as Pods, Deployments, and Services. However, sometimes we need Kubernetes to understand new types of resources specific to our applications.

A **Custom Resource (CR)** is an extension of the Kubernetes API that allows us to define our own resource types. It represents a custom object that users can create and manage in the cluster.

A **CustomResourceDefinition (CRD)** is used to define these custom resources. It tells Kubernetes about the new resource type, including its name, schema, and API group.

For example, in Gateway API:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
```

Here:
- `Gateway` is the custom resource name
- `networking.k8s.io` is the API group

Once the CRD is installed, Kubernetes recognizes the new resource and allows users to create and manage it like any built-in Kubernetes object.

## Why we need operators?
Kubernetes provides powerful native resources such as Deployments, Services, StatefulSets, and Ingress to manage applications. For many workloads, these built-in resources are sufficient to deploy and run applications successfully.

However, modern applications — especially stateful systems like databases, message queues, and monitoring platforms — often require more than just deployment.

For example, consider managing a database application manually in Kubernetes:

- Creating Deployments or StatefulSets
- Configuring persistent storage
- Managing backups and restores
- Handling upgrades safely
- Performing failover or recovery
- Monitoring application health

These operational tasks usually require human intervention, scripts, or external automation tools.

As infrastructure grows, manually handling these repetitive tasks becomes difficult, error-prone, and harder to scale.

## The Project: `StaticWebsite` Operator

### The Problem
Consider the example of a deploying a static website in Kubernetes, we may require manually creating multiple resources such as
- Deployment
- Service
- ConfigMap
- Ingress / Gateway API

Whenever a change is required, The engineers need to update and manage these resources individually.

This approach works, but as the number of applications grows, managing these resources becomes repetitive and harder to maintain. 

### Simplifying the problem with StaticWebsite CustomResource
Instead of manually creating multiple Kubernetes resources, what if we could deploy a website using a *single kubernetes object?*

This is exactly what our custom operator will solve. We will create a custom resource called
```yaml
kind: StaticWebsite
```

This `StaticWebsite` resource acts as a higher-level abstraction for deploying websites. Instead of manually creating Deployments, Services, Gateway API resources, users only need to define the website configuration in a single custom resource.

For example:
```yaml
apiVersion: platform.eswar.dev
kind: StaticWebsite
metadata:
  name: portfolio
spec:
  image: nginx:latest
  replicas: 2
  domain: portfolio.eswar.local
```

When this resources is created:
- A Deployment will be created automatically
- A Service to route the traffic to deployed pods will be created automatically
- An Ingress/Gateway API resources will be created to route the public traffic automatically

### What we will build
In this series, we will build a custom Kubernetes Operator called StaticWebsite Operator.

The Operator will continuously watch for `StaticWebsite` resources and automatically provision the required Kubernetes resources behind the scenes.

The high-level workflow looks like

```mermaid
flowchart TD
A[StaticWebsite CR] --> B[Operator Watches Resource]
B --> C[Create Deployment, Service, Ingress/Gateway]
C --> D[Website becomes available]
```

## The `StaticWebsite` Operator project structure
Our project is organized into two main directories:

- `sw_operator/` – Contains the Kubernetes Operator source code, including the controller logic responsible for watching the StaticWebsite Custom Resource and creating the required Kubernetes resources.
- `kubernetes/` – Contains the Kubernetes manifests required to deploy the operator into the cluster, such as CRDs, RBAC permissions, Deployment manifests, and other supporting resources.

This separation helps keep the operator implementation and deployment resources organized and easier to manage.

```commandline
.
├── Dockerfile
├── README.md
├── kubernetes
│   ├── crd
│   │   └── staticwebsite-crd.yaml
│   ├── deployment
│   │   ├── operator.yaml
│   │   └── secret.yaml
│   ├── rbac
│   │   ├── clusterrole.yaml
│   │   ├── clusterrolebinding.yaml
│   │   └── serviceaccount.yaml
│   └── sample
│       └── website.yaml
├── requirements.txt
└── sw_operator
    ├── __init__.py
    ├── builders
    │   ├── __init__.py
    │   ├── configmap.py
    │   ├── deployment.py
    │   ├── gateway.py
    │   ├── owner_reference.py
    │   └── service.py
    ├── clients
    │   ├── __init__.py
    │   └── kubernetes.py
    ├── config.py
    ├── handlers
    │   ├── __init__.py
    │   └── main.py
    ├── main.py
    ├── reconcilers
    │   ├── __init__.py
    │   ├── deployment.py
    │   ├── gateway.py
    │   ├── service.py
    │   ├── staticwebsite.py
    │   └── status.py
    └── utils
        ├── __init__.py
        └── main.py

```

## Creating the StaticWebsite CRD and CR

Our objective is to create a CRD for StaticWebsite CR, which will accept the `image`, `replicas`, `domain`, `port`, `targetPort`, resources as input and deploys our static website

The below is the CRD for StaticWebsite

```yaml
---
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: staticwebsites.platform.eswar.dev   # the name of the CR
spec:
  group: platform.eswar.dev # the group name of the CR
  scope: Namespaced         # the CRD will be Namespace scope object
  names:
    kind: StaticWebsite     # defining the kind of the CR
    plural: staticwebsites  # the plural naming convention for CR
    shortNames:             # the short naming convention for CR
      - sw
    singular: staticwebsite # the singular naming convention for CR
  versions:
    - name: v1alpha1        # the version of the CR
      served: true          # the API Server will server this version
      storage: true         # the etcd will store this version

      schema:               # the schema of the CR
        openAPIV3Schema: 
          type: object
          properties:
            spec:
              type: object
              properties:
                image:
                  type: string
                replicas:
                  type: integer
                  minimum: 1
                  maximum: 10
                domain:
                  type: string
                port:
                  type: integer
                  minimum: 1
                  maximum: 65535
                targetPort:
                  type: integer
                  minimum: 1
                  maximum: 65535
                resources:
                  type: object
                  properties:
                    requests:
                      type: object
                      properties:
                        cpu:
                          type: string
                        memory:
                          type: string
                      required:
                        - cpu
                        - memory
                    limits:
                      type: object
                      properties:
                        cpu:
                          type: string
                        memory:
                          type: string
                      required:
                        - cpu
                        - memory
              required:           # the required values under CR spec
                - image
                - replicas
                - port
                - targetPort
                - domain
            status:               # this will be useful to display the status of the CR
              type: object
              properties:
                phase:
                  type: string
                deploymentName:
                  type: string
                serviceName:
                  type: string
                replicas:
                  type: integer
                availableReplicas:
                  type: integer
                readyReplicas:
                  type: integer
      additionalPrinterColumns:   # these values will be displayed when we perform the get operation on CR
        - name: Image
          type: string
          jsonPath: .spec.image
        - name: Replicas
          type: integer
          jsonPath: .status.readyReplicas
        - name: Domain
          type: string
          jsonPath: .spec.domain
        - name: Phase
          type: string
          jsonPath: .status.phase
        - name: Age
          type: date
          jsonPath: .metadata.creationTimestamp
```

Create the CRD by applying the configuration using `kubectl`
```bash
 eswarmaganti~$kubectl apply -f kubernetes/crd/staticwebsite-crd.yaml 
customresourcedefinition.apiextensions.k8s.io/staticwebsites.platform.eswar.dev created

eswarmaganti~$kubectl get crd/staticwebsites.platform.eswar.dev
NAME                                CREATED AT
staticwebsites.platform.eswar.dev   2026-06-03T13:53:23Z
```

Now we will create the staticwebsite resource by using our CRD using the below the yaml manifest 

```yaml
#
# The manifest to deploy the staticwebsite CustomResource
#
---
apiVersion: platform.eswar.dev/v1alpha1
kind: StaticWebsite
metadata:
  name: portfolio
  labels:
    kubernetes.io/name: my-staticwebsite
spec:
  image: nginx:1.31-alpine
  replicas: 2
  port: 80
  targetPort: 80
  domain: portfolio.eswar.local
```

```bash
eswarmaganti~$kubectl apply -f kubernetes/sample/website.yaml 
staticwebsite.platform.eswar.dev/portfolio created

eswarmaganti~$kubectl get sw 
NAME        IMAGE               REPLICAS   DOMAIN                  PHASE   AGE
portfolio   nginx:1.31-alpine              portfolio.eswar.local           13s

```

Although the StaticWebsite Custom Resource is successfully created, Kubernetes does not automatically create the required Deployment, Service, or Gateway resources. This is because our operator is not yet running to watch for changes and create these resources.

## Conclusion

In this article, we explored the fundamentals of Kubernetes Operators and understood why they are needed to automate application-specific operations in Kubernetes. We covered core concepts such as **Custom Resources (CRs)**, **CustomResourceDefinitions (CRDs)**, and how operators extend Kubernetes behavior without modifying Kubernetes itself.

We also looked at the problem our **StaticWebsite Operator** aims to solve, explored the project structure, and created our first `StaticWebsite` Custom Resource.

At this stage, although the Custom Resource exists, the operator logic responsible for watching changes and creating the required Kubernetes resources is not yet implemented.

In the next part of this series, we will build the **operator controller**, implement the reconciliation logic, and deploy the operator to automatically create and manage Kubernetes resources such as `Deployment`, `Service`, and `Gateway` based on the `StaticWebsite` Custom Resource.
