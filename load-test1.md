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
<img width="892" alt="image" src="https://github.com/KumKeeHyun/perisco/assets/44857109/c8cb1a39-dc95-494f-b064-d21f75c5832d">
<img width="2546" alt="image" src="https://github.com/KumKeeHyun/perisco/assets/44857109/568f3fc4-31fc-4312-a920-aad89b9143d3">


# Test2

- Minikube, Calico CNI, containerd, 1 Node, 8vcpu, 32Gi mem
- webapp replica 20, books replica 3, authors replica 3
- 200vu, 15s-2m-15s
- total 33207 requests
- perisco output
  - `k6 -> webapp` total requests: 33207
    - `cat perisco-output.txt | grep "k6/0.46.0" | wc -l`
  - `webapp -> books,authors` total requests: 66414
    - `cat perisco-output.txt | grep "\"Ruby\"" | wc -l`

<img width="2547" alt="image" src="https://github.com/KumKeeHyun/perisco/assets/44857109/5eee8520-1941-429a-9b97-f12599ce8986">
<img width="2546" alt="image" src="https://github.com/KumKeeHyun/perisco/assets/44857109/b9946b22-45dc-4313-8830-8ae89ab8020f">
<img width="2546" alt="image" src="https://github.com/KumKeeHyun/perisco/assets/44857109/d270f924-2e6a-4dc4-a65c-8d2322e835d1">
