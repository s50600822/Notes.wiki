[kernel.org doc](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html)

[Cgroups V2: Before You Jump In](https://www.youtube.com/watch?v=WxZK-UXKvXk)

if your system support cgroupv2, you should see both:
```bash
bash-4.4# grep cgroup /proc/filesystems
nodev	cgroup
nodev	cgroup2
```

[systemd core: refuse cgroupv1 unless SYSTEMD_CGROUP_ENABLE_LEGACY_FORCE](https://github.com/systemd/systemd/pull/31442/files)


| Feature                 | cgroup v1                                       | cgroup v2                                       |
|-------------------------|-------------------------------------------------|-------------------------------------------------|
| **Hierarchical Structure** | Hierarchical structure with independent controller hierarchies | Unified hierarchy shared by all controllers     |
| **Mount Points**           | Controllers mounted under /sys/fs/cgroup/<controller> | Controllers typically mounted under /sys/fs/cgroup |
| **File System**            | Utilizes cgroupfs pseudo file system           | Utilizes normal file system with directories and files |
| **Controllers**            | Each controller manages specific resources independently | Controllers are more unified and flexible        |
| **Resource Distribution**  | Complex distribution due to separate hierarchies | Unified and consistent resource distribution    |
| **Backward Compatibility** | Maintains backward compatibility with older kernels | Requires newer kernel, may lack compatibility   |
| **Features**               | Limited features and flexibility               | More features and flexibility, including per-thread cgroups |


https://bugs.openjdk.org/browse/JDK-8230305

https://kubernetes.io/docs/concepts/architecture/cgroups/

https://github.com/containerd/cgroups

https://github.com/KimMachineGun/automemlimit

https://github.com/google/cadvisor

https://github.com/kubernetes/kubernetes/tree/master/vendor/github.com/containerd/cgroups

https://github.com/kubernetes/kubernetes/pull/112977