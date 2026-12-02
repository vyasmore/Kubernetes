---


---

<h1 id="kubernetes">Kubernetes</h1>
<p>Kubernetes is a <strong>portable, extensible, open source platform for managing containerized workloads and services that facilitate both declarative configuration and automation</strong>. It has a large, rapidly growing ecosystem. Kubernetes services, support, and tools are widely available.</p>
<p>An <strong>open-source container orchestration system that automates deploying, scaling, and managing containerized applications across clusters of machines</strong>. Originally created by Google and now maintained by the Cloud Native Computing Foundation (CNCF), it lets you define your desired application state in configuration files (typically YAML) and continuously reconciles the cluster to match the file.</p>
<h2 id="need-of-kubernetes--">Need of kubernetes :-</h2>
<p>Containers are a good way to bundle and run your applications. In a production environment, you need to manage the containers that run the applications and ensure that there is no downtime. For example, if a container goes down, another container needs to start. Wouldn’t it be easier if this behavior was handled by a system?</p>
<p>That’s how Kubernetes comes to the rescue! Kubernetes provides you with a framework to run distributed systems resiliently. It takes care of scaling and failover for your application, provides deployment patterns, and more. For example: Kubernetes can easily manage a canary deployment for your system.</p>
<h3 id="kubernetes-provides--">Kubernetes provides :-</h3>
<ul>
<li><strong>Service discovery and load balancing</strong> Kubernetes can expose a container using a DNS name or its own IP address. If traffic to a container is high, Kubernetes is able to load balance and distribute the network traffic so that the deployment is stable.</li>
<li><strong>Storage orchestration</strong> Kubernetes allows you to automatically mount a storage system of your choice, such as local storage, public cloud providers, and more.</li>
<li><strong>Automated rollouts and rollbacks</strong> You can describe the desired state for your deployed containers using Kubernetes, and it can change the actual state to the desired state at a controlled rate. For example, you can automate Kubernetes to create new containers for your deployment, remove existing containers and adopt all their resources to the new container.</li>
<li><strong>Automatic bin packing</strong> You provide Kubernetes with a cluster of nodes that it can use to run containerized tasks. You tell Kubernetes how much CPU and memory (RAM) each container needs. Kubernetes can fit containers onto your nodes to make the best use of your resources.</li>
<li><strong>Self-healing</strong> Kubernetes restarts containers that fail, replaces containers, kills containers that don’t respond to your user-defined health check, and doesn’t advertise them to clients until they are ready to serve.</li>
<li><strong>Secret and configuration management</strong> Kubernetes lets you store and manage sensitive information, such as passwords, OAuth tokens, and SSH keys. You can deploy and update secrets and application configuration without rebuilding your container images, and without exposing secrets in your stack configuration.</li>
<li><strong>Batch execution</strong> In addition to services, Kubernetes can manage your batch and CI workloads, replacing containers that fail, if desired.</li>
<li><strong>Horizontal scaling</strong> Scale your application up and down with a simple command, with a UI, or automatically based on CPU usage.</li>
<li><strong>IPv4/IPv6 dual-stack</strong> Allocation of IPv4 and IPv6 addresses to Pods and Services.</li>
<li><strong>Designed for extensibility</strong> Add features to your Kubernetes cluster without changing upstream source code.</li>
</ul>
<h3 id="diagram-of-kubernetes--">Diagram of kubernetes :-</h3>
<p><img src="https://kubernetes.io/images/docs/Container_Evolution.svg" alt="Deployment evolution"></p>
<h3 id="containers-deployment--">Containers deployment :-</h3>
<p>Containers are similar to VMs, but they have relaxed isolation properties to share the Operating System (OS) among the applications. Therefore, containers are considered lightweight. Similar to a VM, a container has its own filesystem, share of CPU, memory, process space, and more. As they are decoupled from the underlying infrastructure, they are portable across clouds and OS distributions.</p>
<h4 id="containers-have-become-popular-because-they-provide-extra-benefits-such-as--">Containers have become popular because they provide extra benefits, such as :-</h4>
<ul>
<li>Agile application creation and deployment: increased ease and efficiency of container image creation compared to VM image use.</li>
<li>Continuous development, integration, and deployment: provides reliable and frequent container image build and deployment with quick and efficient rollbacks (due to image immutability).</li>
<li>Dev and Ops separation of concerns: create application container images at build/release time rather than deployment time, thereby decoupling applications from infrastructure.</li>
<li>Observability: not only surfaces OS-level information and metrics, but also application health and other signals.</li>
<li>Environmental consistency across development, testing, and production: runs the same on a laptop as it does in the cloud.</li>
<li>Cloud and OS distribution portability: runs on Ubuntu, RHEL, CoreOS, on-premises, on major public clouds, and anywhere else.</li>
<li>Application-centric management: raises the level of abstraction from running an OS on virtual hardware to running an application on an OS using logical resources.</li>
<li>Loosely coupled, distributed, elastic, liberated micro-services: applications are broken into smaller, independent pieces and can be deployed and managed dynamically – not a monolithic stack running on one big single-purpose machine.</li>
<li>Resource isolation: predictable application performance.</li>
<li>Resource utilization: high efficiency and density.</li>
</ul>

