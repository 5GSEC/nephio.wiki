Here's a simple tutorial for setting up Nephio with SPIRE:

## Nephio and SPIRE Setup Tutorial

### 1. Set up Nephio

Follow the Nephio installation guide for GCE at https://docs.nephio.org/docs/guides/install-guides/

### 2. Update catalog

```
rm -rf catalog
git clone https://github.com/5gsec/catalog
```

### 3. Deploy regional cluster

Follow instructions at https://docs.nephio.org/docs/guides/user-guides/exercise-1-free5gc/ to deploy the regional cluster only.

Check cluster status:
```
kubectl get cl
```

### 4. Get regional cluster kubeconfig

```
kubectl get secret regional-kubeconfig -o jsonpath='{.data.value}' | base64 -d > $HOME/.kube/regional-kubeconfig
export KUBECONFIG=$HOME/.kube/config:$HOME/.kube/regional-kubeconfig

# Copy to /tmp/kubeconfigs
mkdir -p /tmp/kubeconfigs
cp $HOME/.kube/regional-kubeconfig /tmp/kubeconfigs/regional
```

### 5. Deploy SPIRE server

```
kubectl create secret generic -n spire kubeconfigs --from-file /tmp/kubeconfigs
cd catalog/nephio/optional
kpt live init spire
kpt live apply spire
```

### 6. Deploy SPIRE agent

`cd spire-agent` and edit the server address and server port:

https://github.com/5GSEC/catalog/blob/0561241f2cd7059791661b7e61f195b9085df712/nephio/optional/spire-agent/spire-agent.yaml#L52
![image](https://github.com/user-attachments/assets/a9f475c5-bcb5-4d34-9ba1-c51e5b8b7e62)
Here server address can be found with `kubectl get nodes -o wide` and copy the IP, and server port using `kubectl get svc -n spire` and copy the spire-server port (it should start with 30000)

![image](https://github.com/user-attachments/assets/50fb28f9-409c-4709-8587-703d5029271d)

Change port:IP here too same as above
```
kubectl apply -f spire-agent.yaml -f spiffe-csi.yaml
```

Verify agent and CSI driver deployment.

### 7. Register workloads

Register node:
```
kubectl exec -it -nspire statefulset/spire-server -- \
  /opt/spire/bin/spire-server entry create \
    -node \
    -spiffeID spiffe://example.org/node \
    -selector k8s_psat:cluster:kind
```

Register nephio-operator:
```
kubectl exec -it -nspire statefulset/spire-server -- \
  /opt/spire/bin/spire-server entry create \
    -parentID spiffe://example.org/node \
    -spiffeID spiffe://example.org/nephio \
    -selector k8s:ns:nephio-system
```

Your Nephio environment with SPIRE should now be set up and ready to use.

Here are the additional steps formatted in Markdown to continue the tutorial:

## 8. Port forwarding and cloning repository

In a new terminal window, set up port forwarding:
```bash
kubectl port-forward -n spire svc/spire-oidc 8888:8888 &
```

Clone the Workload-Identity-in-K8s repository:
```bash
git clone https://github.com/PrimalPimmy/Workload-Identity-in-K8s
cd Workload-Identity-in-K8s/vault-oidc
```

## 9. Configure Vault

Follow Part 3 of the tutorial at: https://spiffe.io/docs/latest/keyless/vault/readme/

Make the following changes:

Configure the JWT authentication method:
```bash
vault write auth/jwt/config oidc_discovery_url=http://localhost:8888 default_role="dev"
```

Update the policy in `vault/vault-policy.hcl`:
```hcl
path "secret/my-super-secret" {
  capabilities = ["create", "read"]
}
```

## 10. Write policy and configure role

Write the policy:
```bash
vault policy write my-dev-policy ./vault/vault-policy.hcl
```

Configure the role:
```bash
vault write auth/jwt/role/dev \
    role_type=jwt \
    user_claim=sub \
    bound_audiences=TESTING \
    bound_subject=spiffe://example.org/nephio \
    default token_ttl=24h \
    token_policies=my-dev-policy
```



## 11. Setting up the modified nephio-operator


Then do the following:
```
git clone https://github.com/5GSEC/nephio
cd nephio && git checkout spire
```

### Update the IP address of vault inside Nephio code (will be depricated once configmap is set)
https://github.com/5GSEC/nephio/blob/265c79991dbca8f2934b6f0cfbcb8e52fac264ed/controllers/pkg/reconcilers/spire-bootstrap/reconciler.go#L129
![image](https://github.com/user-attachments/assets/28e6bcc2-3f2a-4a2e-a813-994c2c1be103)
```
cd operators/nephio-controller-manager/
make docker-build-local
kind load docker-image nephio/nephio-operator:ubuntu --name kind
```

### Then open catalog folder in a new terminal (make sure it is in branch spire) and
```
cd catalog/nephio/core/nephio-operator/app/controller/
kubectl delete -f deployment-controller.yaml
kubectl apply -f deployment-controller.yaml
```

## 12. Check the logs for the nephio-operator, for example:
```
kubectl logs -n nephio-system nephio-controller-7995d48474-kwn2s -c controller
```