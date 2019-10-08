This page will record the CPU utilization (without load) for each official release.

- Using 3 node kubernetes cluster.
- Instance specs:
  - 2 vCPU
  - 4 GB RAM

#### Before installing longhorn
---------------------------

> $ kubectl top node
```
NAME                     CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
controller               219m         10%    1212Mi          31%       
longhorn-01              74m          3%     799Mi           20%       
longhorn-02              99m          4%     878Mi           22%       
longhorn-03              105m         5%     822Mi           21% 
```
---

- Longhorn version:
  - Longhorn manager:   longhorn/longhorn-manager@227c328
  - Longhorn engine:      longhorn/longhorn-engine@4c0954f

#### Longhorn installed - without any workload
-----------------------------------------

> $ kubectl top node
```
NAME                     CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
controller               228m         11%    1300Mi          33%       
longhorn-01              391m         19%    1196Mi          31%       
longhorn-02              315m         15%    1073Mi          27%       
longhorn-03              394m         19%    1038Mi          27%     
```

> $ kubectl top pod -n longhorn-system 
```
NAME                                        CPU(cores)   MEMORY(bytes)   
csi-attacher-799cdf866b-c5xgw               1m           4Mi             
csi-attacher-799cdf866b-njj2w               3m           7Mi             
csi-attacher-799cdf866b-qlfnh               1m           4Mi             
csi-provisioner-7f4bccb59-9zphg             1m           5Mi             
csi-provisioner-7f4bccb59-b28xb             3m           7Mi             
csi-provisioner-7f4bccb59-qf6h5             1m           4Mi             
engine-image-ei-605a0f3e-98tc7              4m           1Mi             
engine-image-ei-605a0f3e-g2bv5              5m           1Mi             
engine-image-ei-605a0f3e-rzr87              5m           12Mi            
instance-manager-e-1992263f                 4m           6Mi             
instance-manager-e-4cdeaa4b                 7m           6Mi             
instance-manager-e-a3a8d7c7                 7m           6Mi             
instance-manager-r-13b1a15b                 5m           6Mi             
instance-manager-r-55eef258                 5m           6Mi             
instance-manager-r-6add1e50                 6m           6Mi             
longhorn-csi-plugin-bcccl                   1m           9Mi             
longhorn-csi-plugin-dmdpf                   1m           9Mi             
longhorn-csi-plugin-vsvwd                   0m           9Mi             
longhorn-driver-deployer-5b4ccbb698-n9gkm   1m           7Mi             
longhorn-manager-5ch49                      9m           23Mi            
longhorn-manager-6mqjt                      17m          23Mi            
longhorn-manager-c498f                      12m          23Mi            
longhorn-ui-767f8df58f-l8vdm                0m           2Mi   
```


#### Longhorn installed - one volume (detached)
------------------------------------------

> $ kubectl top node
```
NAME                     CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
controller               260m         13%    1300Mi          33%       
longhorn-01              390m         19%    1201Mi          31%       
longhorn-02              330m         16%    1078Mi          28%       
longhorn-03              433m         21%    1048Mi          27%       
```

> $ kubectl top pod -n longhorn-system 
```
NAME                                        CPU(cores)   MEMORY(bytes)   
csi-attacher-799cdf866b-c5xgw               1m           4Mi             
csi-attacher-799cdf866b-njj2w               3m           7Mi             
csi-attacher-799cdf866b-qlfnh               1m           4Mi             
csi-provisioner-7f4bccb59-9zphg             1m           5Mi             
csi-provisioner-7f4bccb59-b28xb             3m           7Mi             
csi-provisioner-7f4bccb59-qf6h5             1m           4Mi             
engine-image-ei-605a0f3e-98tc7              4m           1Mi             
engine-image-ei-605a0f3e-g2bv5              5m           1Mi             
engine-image-ei-605a0f3e-rzr87              5m           12Mi            
instance-manager-e-1992263f                 4m           6Mi             
instance-manager-e-4cdeaa4b                 7m           6Mi             
instance-manager-e-a3a8d7c7                 6m           6Mi             
instance-manager-r-13b1a15b                 7m           6Mi             
instance-manager-r-55eef258                 4m           6Mi             
instance-manager-r-6add1e50                 6m           6Mi             
longhorn-csi-plugin-bcccl                   1m           9Mi             
longhorn-csi-plugin-dmdpf                   0m           9Mi             
longhorn-csi-plugin-vsvwd                   1m           9Mi             
longhorn-driver-deployer-5b4ccbb698-n9gkm   0m           7Mi             
longhorn-manager-5ch49                      15m          23Mi            
longhorn-manager-6mqjt                      30m          23Mi            
longhorn-manager-c498f                      12m          23Mi            
longhorn-ui-767f8df58f-l8vdm                1m           2Mi   
```

#### Longhorn installed - one volume (attached)
------------------------------------------

> $ kubectl top node
```
NAME                     CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
controller               259m         12%    1312Mi          34%       
longhorn-01              406m         20%    1245Mi          32%       
longhorn-02              324m         16%    1091Mi          28%       
longhorn-03              404m         20%    1058Mi          27%  
```


> $ kubectl top pod -n longhorn-system 
```
NAME                                        CPU(cores)   MEMORY(bytes)   
csi-attacher-799cdf866b-c5xgw               1m           4Mi             
csi-attacher-799cdf866b-njj2w               3m           7Mi             
csi-attacher-799cdf866b-qlfnh               1m           4Mi             
csi-provisioner-7f4bccb59-9zphg             1m           5Mi             
csi-provisioner-7f4bccb59-b28xb             3m           7Mi             
csi-provisioner-7f4bccb59-qf6h5             1m           4Mi             
engine-image-ei-605a0f3e-98tc7              4m           1Mi             
engine-image-ei-605a0f3e-g2bv5              4m           7Mi             
engine-image-ei-605a0f3e-rzr87              6m           12Mi            
instance-manager-e-1992263f                 5m           6Mi             
instance-manager-e-4cdeaa4b                 9m           15Mi            
instance-manager-e-a3a8d7c7                 5m           6Mi             
instance-manager-r-13b1a15b                 7m           17Mi            
instance-manager-r-55eef258                 5m           17Mi            
instance-manager-r-6add1e50                 7m           17Mi            
longhorn-csi-plugin-bcccl                   1m           9Mi             
longhorn-csi-plugin-dmdpf                   1m           9Mi             
longhorn-csi-plugin-vsvwd                   1m           9Mi             
longhorn-driver-deployer-5b4ccbb698-n9gkm   0m           7Mi             
longhorn-manager-5ch49                      11m          24Mi            
longhorn-manager-6mqjt                      24m          25Mi            
longhorn-manager-c498f                      22m          28Mi            
longhorn-ui-767f8df58f-l8vdm                1m           2Mi    
```