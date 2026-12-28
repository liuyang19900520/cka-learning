# 学习计划

初稿：按每周约 8 小时、有 Docker 基础、10 周估算。摸底后再按实际情况调整。

| 周 | 内容 | 完成标准 | 进度 |
|---|---|---|---|
| 1 | 环境、架构、kubectl、Pod | 不查文档建出 Pod 并导出 YAML | [ ] |
| 2 | Deployment、ConfigMap、Secret、HPA、自愈 | 滚动更新和回滚各做一次 | [ ] |
| 3 | 调度：requests/limits、affinity、taint、准入 | 能解释并修好 Pending 的 Pod | [ ] |
| 4 | Service、CoreDNS、NetworkPolicy | 写出限制入站和出站的策略并验证 | [ ] |
| 5 | Ingress、Gateway API、存储 | 两种方式各暴露一个服务；动态供给 PVC | [ ] |
| 6 | kubeadm 安装、升级、高可用 | 从零建集群并升一个小版本 | [ ] |
| 7 | RBAC、Helm、Kustomize、CRD、Operator、CNI/CSI/CRI | 限定权限的 ServiceAccount 通过 `auth can-i` 验证 | [ ] |
| 8 | 排错一：节点、kubelet、控制面静态 Pod | 修好人为弄坏的集群 | [ ] |
| 9 | 排错二：网络、日志、资源监控；killer.sh 第一次 | 错题全部复盘 | [ ] |
| 10 | 限时练习；killer.sh 第二次 | 模拟考稳定过线后预约考试 | [ ] |
