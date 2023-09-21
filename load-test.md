# Minikube Node Spec
<img width="2291" alt="image" src="https://github.com/KumKeeHyun/perisco/assets/44857109/707b8279-bb85-42d5-b3ce-6351d50631ab">


# Test1
- https://snapshots.raintank.io/dashboard/snapshot/tsPNCEYgViqOta156FxUHz0sYaaU5St0?orgId=2
- Minikube, Calico CNI, containerd, 1 Node, 8vcpu, 32Gi mem
- webapp replica 10, books replica 2, authors replica 2
- 100vu, 15s-2m-15s
- total 34785 requests
- perisco output
  - `k6 -> webapp` total requests: 34785
    - `cat perisco-output.txt | grep "k6/0.46.0" | wc -l`
  - `webapp -> books,authors` total requests: 69570
    - `cat perisco-output.txt | grep "\"Ruby\"" | wc -l`

<img width="2260" alt="image" src="https://github.com/KumKeeHyun/perisco/assets/44857109/af8f61d2-df9d-48a0-9468-e0fbdf6f51bc">
<img width="2538" alt="image" src="https://github.com/KumKeeHyun/perisco/assets/44857109/72d4297e-f6f5-4876-9650-2f7a5d8c314e">
<img width="2538" alt="image" src="https://github.com/KumKeeHyun/perisco/assets/44857109/c53942ed-77f1-4ef9-a612-e6e1b32057b8">
