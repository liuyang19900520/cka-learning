# 学习任务清单

目标：从 0 掌握 Kubernetes，通过 CKA，再通过 CKS。
不定完成日期和每周时长：按顺序做任务，达到过关标准才打勾。每次做一个，做多久都行。

每次开始先花几分钟重做一两道旧题，再做下一个没打勾的任务。

## 阶段 0：地基

| # | 任务 | 过关标准 | 进度 |
|---|---|---|---|
| 1 | Linux：文件、权限、进程、vim | 不查资料改权限、找进程、用 vim 改文件 | [ ] |
| 2 | Linux：systemd、journalctl | 能查一个服务为什么起不来 | [ ] |
| 3 | 网络：IP/CIDR、端口、DNS、路由 | 能算网段，能查 DNS 和端口是否通 | [ ] |
| 4 | TLS 证书和 YAML | 能解释一次 HTTPS 请求，手写嵌套 YAML | [ ] |
| 5 | 容器：镜像、Dockerfile | 自己构建并运行一个镜像 | [ ] |
| 6 | 容器：网络、卷、namespace/cgroup | 运行一个多容器应用 | [ ] |

## 阶段 1：CKA 知识点

| # | 任务 | 过关标准 | 进度 |
|---|---|---|---|
| 7 | 装环境：kubectl、kind；认识架构 | 起一个集群，说出各组件做什么 | [ ] |
| 8 | Pod 和 kubectl | 不查文档建 Pod 并导出 YAML | [ ] |
| 9 | Deployment、滚动更新、回滚、自愈 | 更新和回滚各做一次 | [ ] |
| 10 | DaemonSet、Job、CronJob | 各建一个并验证 | [ ] |
| 11 | ConfigMap、Secret | 给应用注入配置 | [ ] |
| 12 | requests/limits、HPA | 应用能自动扩缩 | [ ] |
| 13 | 调度：affinity、taint/toleration、准入 | 修好 Pending 的 Pod | [ ] |
| 14 | Service、CoreDNS | 画出并验证请求路径 | [ ] |
| 15 | NetworkPolicy、CNI | 限制入站和出站并验证 | [ ] |
| 16 | Ingress、Gateway API | 两种方式各暴露一个服务 | [ ] |
| 17 | 存储：PV、PVC、StorageClass | 动态供给并验证数据保留 | [ ] |
| 18 | RBAC、ServiceAccount | `auth can-i` 验证最小权限 | [ ] |
| 19 | CRD、Operator | 装一个 Operator 并创建它的资源 | [ ] |
| 20 | kubeadm 建集群、CRI、CSI | 在虚拟机上从零建 1+2 节点集群 | [ ] |
| 21 | 升级、etcd 备份恢复 | 升一个小版本，备份后恢复 | [ ] |
| 22 | 高可用控制面 | 能说清拓扑并建出多控制面 | [ ] |
| 23 | Helm、Kustomize | 用两种方式各装一个组件 | [ ] |

## 阶段 2：排错和考试

| # | 任务 | 过关标准 | 进度 |
|---|---|---|---|
| 24 | 排错：节点、kubelet、控制面静态 Pod | 修好人为弄坏的集群 | [ ] |
| 25 | 排错：Service、DNS、网络 | 每类故障 10 分钟内定位 | [ ] |
| 26 | 排错：日志、资源监控 | 找出异常 Pod 和原因 | [ ] |
| 27 | 限时练习，错题重做 | 连续两套 ≥ 75% | [ ] |
| 28 | 购买 CKA，killer.sh 两次 | 错题都能独立重做 | [ ] |
| 29 | **考 CKA** | 通过 | [ ] |

## 阶段 3：CKS

考过 CKA 后开始，大纲见 [cks.md](cks.md)，开始前重新核对。

| # | 任务 | 进度 |
|---|---|---|
| 30 | Cluster Setup：NetworkPolicy、CIS benchmark、Ingress TLS、二进制校验 | [ ] |
| 31 | Cluster Hardening：RBAC、ServiceAccount、API 访问、升级 | [ ] |
| 32 | System Hardening：主机精简、AppArmor、seccomp | [ ] |
| 33 | 微服务漏洞：Pod Security、Secret、沙箱、Cilium/Istio 加密 | [ ] |
| 34 | 供应链：镜像精简、SBOM、签名、静态分析 | [ ] |
| 35 | 运行时：Falco、audit log、不可变容器 | [ ] |
| 36 | 限时练习、killer.sh、**考 CKS** | [ ] |

考试要求和 Kubernetes 版本会变，买考试前重新核对 [exam.md](exam.md)。
