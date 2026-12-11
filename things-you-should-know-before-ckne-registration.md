# Things you should know before registering for CKNE Exam

## 1. Cilium

Cilium is the chosen CNI for the CKNE exam. You should have solid understanding on Cilium, Installation and Configuration, Encryption (IPsec, Wireguard), Mutli-ClusterMesh, Egress Gateway, L7 Network Policy, etc... Not to mention, you should've familarized yourself with Cilium official documentation.

## 2. Inference Extension on Gateway API

As Inference is the new Software, there are increasingly demands for running Inference on GPUs, and Kubernetes are the de-facto orchestration layer for this workload. You should have solid grasp on Inference Extension on Gateway API, and the best way to experiment with this is to play around with llm-d simulator. It can be run on CPUs.

## 3. Linux Foundation and Networking

People always take Kubernetes Networking for granted. To ace CKNE, you should've solid grasp on the underlying networking - How pod traffic works, tracing packets within Kubernetes, identify VethPair of a pod to node, use `tcpdump` to filter packets going through a network interface on node; using `ip` to check network interfaces, run `iptables-save` to observe how Kubernetes Services converted into raw linux iptables rules, and more...

## 4. Kubernetes Network Troubleshooting

While nowadays AI Agents could do all the heavy lifting on troubleshooting, being able to troubleshoot as a human allows you to leverage AI better and be accountable of the output from AI. For CKNE exam, you should be able to quickly pinpoint the state of the clusters, knowing how to troubleshoot and isolate one layer at a time, run `kubectl debug` with netshoot to spin up ephemeral pods, and last but not least, have the mental model of what should/shouldn't go wrong, having that troubleshooting muscle and intuition to look at things. 

## 5. Miscellaneous Toolings

There are more tools involved in CKNE exams, such as:

- Istio: AuthorizationPolicy, PeerAuthentication
- Hubble: Cilium observability solution
- Jaeger: Tracing
- Multus: Multi-Interface Pods
- CertManager: TLS Cert with Gateway APi
- CoreDNS: Modifying CoreDNS ConfigMap, or using DNS related attributes like `DNSConfig`, using FQDN, ...etc
