> ## Manual Install

# We need to Install a CRD first

```shell
# ===== Step 1: Create the namespace =====
kubectl create namespace kafka

# ===== Step 2. Pull and unpack the Helm chart locally =====
helm pull oci://quay.io/strimzi-helm/strimzi-kafka-operator --untar

# ===== Step 3. Apply only the Strimzi CRDs first (using --server-side for large CRD schemas) =====
kubectl apply --server-side -f strimzi-kafka-operator/crds/

# ===== Step 4. Verify the Kafka CRDs are registered =====
kubectl get crds | grep strimzi.io

# ===== Step 5. Install the Cluster Operator from the local chart (or OCI registry) =====
helm install strimzi-cluster-operator ./strimzi-kafka-operator \
  --namespace kafka \
  --set watchAnyNamespace=true
```

# Git repo to install kafka via HELM

```shell

# ===== Step 6: Install Kafka =====
helm install strimzi-cluster-operator oci://quay.io/strimzi-helm/strimzi-kafka-operator \
  --namespace kafka \
  --set watchAnyNamespace=true

# ===== Step 7: Get the pods =======
kubectl get pods -n kafka

# ===== Step 8. Deply the node pool ======
kubectl apply -f KRaft/kafka-cluster.yaml -n kafka
```

# Now install the AKHQ
```shell
# === Step 9. Installing AKHQ =====
helm upgrade --install akhq akhq/akhq -n kafka -f values.yaml
kubectl rollout status deployment/akhq -n kafka
kubectl get pods,svc,ingress -n kafka
```

# Debug

```shell
# ===== Step 9: wait for the kafka to get ready =======
kubectl wait kafka/lxhome-kraft --for=condition=Ready --timeout=300s -n kafka

# ===== Step 10: Get the pods =======
kubectl get pods -n kafka

# ====== Step 11: Producer (type a message, hit Enter, then Ctrl+C) ======
kubectl -n kafka run kafka-producer -ti \
    --image=quay.io/strimzi/kafka:latest-kafka-4.0.0 \
    --rm=true \
    --restart=Never \
    -- bin/kafka-console-producer.sh \
    --bootstrap-server lxhome-kafka-kafka-bootstrap:9092 \
    --topic test-topic

# ===== Step 12: Consumer (read the message back) ========
kubectl -n kafka run kafka-consumer -ti \
    --image=quay.io/strimzi/kafka:latest-kafka-4.0.0 \
    --rm=true \
    --restart=Never \
    -- bin/kafka-console-consumer.sh \
    --bootstrap-server lxhome-kafka-kafka-bootstrap:9092 \
    --topic test-topic --from-beginning

# Use the helm ugrade if there is miss-match

helm upgrade --install strimzi-cluster-operator ./strimzi-kafka-operator \
  --namespace kafka \
  --set watchAnyNamespace=true

# ===== debug ==== to re-install it with HELM

kubectl delete kafka lxhome-kraft -n kafka
kubectl delete kafkanodepool dual-role -n kafka
helm lint ./kafka
helm upgrade --install lxhome-kraft ./kafka -n kafka

```

# For the login to AKHQ

```shell
# Generate SHA-256 hash for your admin password
echo -n 'super-strong-password' | sha256sum | awk '{print $1}'

# Generate a JWT signing secret
openssl rand -base64 48
```