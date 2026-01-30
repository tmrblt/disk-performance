```
#fio-pod
apiVersion: v1
kind: Pod
metadata:
  name: fio-pod
spec:
  containers:
  - name: fio
    image: fedora:40
    command: ["sleep", "infinity"]
    resources:
      requests:
        cpu: "8"
        memory: "8Gi"
      limits:
        cpu: "8"
        memory: "8Gi"
    volumeMounts:
    - name: test-volume
      mountPath: /mnt/data
  volumes:
  - name: test-volume
    persistentVolumeClaim:
      claimName: #YOUR_ODF_PVC_NAME
```

```
#random-rw
fio --name=rand-rw \
  --directory=/mnt/data \
  --size=4G \
  --direct=1 \
  --ioengine=libaio \
  --bs=4k \
  --iodepth=64 \
  --readwrite=randrw \
  --rwmixread=75 \
  --runtime=60 \
  --group_reporting
```

```
#sequential-wr
fio --name=seq-write \
  --directory=/mnt/data \
  --size=4G \
  --direct=1 \
  --ioengine=libaio \
  --bs=1M \
  --readwrite=write \
  --numjobs=1 \
  --runtime=60 \
  --group_reporting
```

