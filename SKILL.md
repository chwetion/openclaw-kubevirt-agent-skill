---
name: kubevirt-vm-manager
description: 在 Kubernetes + KubeVirt + Kube-OVN + Longhorn 环境中管理虚拟机。当用户需要创建、删除、查看或管理 KubeVirt 虚拟机时使用此技能，包括批量部署 VM、从 Kube-OVN 子网分配 IP、磁盘配置等。触发关键词包括：虚拟机、VM、KubeVirt、IP 分配、主机集群，或类似"创建 N 台虚拟机"、"部署一套主机"、"虚拟机规格"等表述。当用户描述一组带有 CPU/内存/磁盘规格和 IP 地址的主机时也应触发，即使没有明确说"虚拟机"。
---

# KubeVirt 虚拟机管理器

此技能将用户的自然语言描述转化为对 [vmtemplate](https://github.com/chwetion/vmtemplate) Helm Chart 的具体操作命令。用户用口语化的方式描述需求，你来生成精确的 `helm` 命令并执行。

## 环境检查

在执行任何操作前，先验证环境可用：

```bash
kubectl cluster-info 2>/dev/null && echo "CLUSTER_OK" || echo "CLUSTER_UNREACHABLE"
helm version --short 2>/dev/null && echo "HELM_OK" || echo "HELM_MISSING"
```

如果任一检查失败，停下来告诉用户缺少什么，不要猜测。

## 集群配置文件

每次执行 VM 操作前，先读取集群配置文件 `~/.vm-cluster-profile.yaml`。如果文件不存在，请用户提供集群信息，然后根据 `references/cluster-profile-template.yaml` 模板创建。

配置文件告诉你：
- OS 模板的友好名称与完整容器镜像地址的映射关系
- 可用的 storageClass 及其别名
- 默认的网络交换机和子网配置
- 集群特定的默认值

配置文件很小，但每次操作都要读，里面的值直接影响命令生成。

## 核心流程：创建虚拟机

用户要求创建虚拟机时，按以下顺序执行：

### 第一步：解析用户意图

从用户的自然语言中提取以下信息：
- **集群名称前缀**（例如"helloworld" → 虚拟机命名为 `helloworld-host-N`，其中 `N` 是这台虚拟机 IP 的主机号，即 IP 地址去掉子网的部分，例如 `192.168.100.2/24` 的主机号为 `2`）
- **虚拟机数量**及分组（例如"前三台 4c8g，后四台 8c16g"）
- **CPU 和内存**（支持简写：`4c8g` → cpu=4, memory=8Gi；`8核16G` → cpu=8, memory=16Gi，转换为参数时最终使用整数核作为 CPU 的单位、使用 `Gi` 作为内存的单位）
- **磁盘规格**（系统盘大小、额外数据盘及其大小）
- **操作系统**（与配置文件中 `os_templates` 的 key 匹配）
- **网络/IP 偏好**（指定具体 IP、指定子网自动分配、或"自动"）

有任何不明确的地方，先问用户确认，不要假设。

### 第二步：分配 IP

如果用户指定了具体 IP，直接使用。否则需要查询可用 IP：

```bash
# 获取集群中所有已分配的 IP
kubectl get ips -o jsonpath='{range .items[*]}{.spec.ipAddress}{"\n"}{end}' 2>/dev/null | sort
```

将查询结果与配置文件中定义的子网做交叉比对，排除以下地址：
- 网络地址和广播地址
- 网关（通常是 .1 或 .254，以配置文件为准）
- 所有已被分配的 IP（来自 `kubectl get ips` 的输出）

将拟分配的 IP 列表展示给用户，等待确认。

### 第三步：组装参数

为每台虚拟机构建完整的参数集，优先级从低到高：
1. Helm Chart 默认值（chart 中的 `values.yaml`）
2. 集群配置文件中的默认值
3. 用户本次指定的值（最高优先级）

利用配置文件将用户的口语化表达映射为实际值：
- "rocky 8.10" → 查找配置文件 `os_templates` 中的 `rocky-8.10`
- "快速存储" / "ssd" → 查找 `storage_classes.fast`
- "4c8g" → `compute.cpu=4`, `compute.memory=8Gi`
- "系统盘 100G + 数据盘 300G" → `disk.system.size=100Gi` + `disk.extends[0].size=300Gi`

### 第四步：生成并预览部署计划

构建汇总表和完整的 helm 命令，一起展示给用户：

```
## 部署计划

| 虚拟机名称          | CPU | 内存   | 系统盘  | 数据盘  | IP 地址         |
| ------------------- | --- | ------ | ------- | ------- | --------------- |
| helloworld-host-2   | 4   | 8Gi    | 100Gi   | -       | 192.168.200.2   |
| ...                 | ... | ...    | ...     | ...     | ...             |

## 将要执行的命令

helm upgrade -i helloworld-host-2 <chart-path> \
  --set compute.cpu=4 \
  --set compute.memory=8Gi \
  ...
```

必须询问：**"确认部署以上虚拟机吗？"** 并等待用户明确批准。

### 第五步：执行部署

仅在用户确认后，逐条执行 helm 命令。每条命令执行后简要报告结果：

```bash
helm upgrade -i <名称> <chart路径> [参数] 2>&1
```

全部部署完成后，查看虚拟机状态：

```bash
kubectl get vm -l app.kubernetes.io/managed-by=Helm | grep <前缀>
```

## Helm Chart 参考

vmtemplate chart 来源于 https://github.com/chwetion/vmtemplate。完整的参数说明和资源映射关系见 `references/helm-chart-params.md`。

Chart 需要在本地可用，检查方式：
```bash
ls ~/vmtemplate/Chart.yaml 2>/dev/null || ls ./vmtemplate/Chart.yaml 2>/dev/null
```
如果找不到，自动拉取：
```bash
git clone https://github.com/chwetion/vmtemplate.git ~/vmtemplate
```

## 其他操作

### 查看虚拟机
```bash
kubectl get vm -o wide -A
```

同时查找 chart 为 vmtemplate 的 helm release

```
helm list -A
```

并向用户展示 vm 是否属于 vmtemplate 的 helm chart 管理

```
| 虚拟机名称        | CPU | 内存 | 系统盘 | 数据盘 | IP 地址       | 是否 helm 管理 |
| ----------------- | --- | ---- | ------ | ------ | ------------- | -------------- |
| helloworld-host-2 | 4   | 8Gi  | 100Gi  | -      | 192.168.200.2 | 是             |
| ...               | ... | ...  | ...    | ...    | ...           | ...            |
```

### 删除虚拟机

用户要求删除时，先列出待删除的 release 及其命名空间并确认：
```bash
helm list -A | grep <前缀>
# 展示列表，等待确认，然后：
helm uninstall <release-name> -n <namespace>
```

### 修改虚拟机
仅允许修改已有虚拟机的资源规格和网络地址，使用 `helm upgrade` 更新参数。执行前先展示变更内容。

## 核心原则

1. **执行前必须确认。** 始终先展示计划，等用户明确同意后再执行。
2. **依赖集群配置文件。** 不要硬编码镜像地址、storageClass 名称或网络参数。
3. **灵活理解，精确执行。** 接受口语化的输入（"rocky 8"、"快速磁盘"、"4c8g"），但生成的 helm 参数必须精确。
4. **清晰汇报。** 执行后展示创建结果和当前状态。
5. **处理 default-values.yaml。** 如果用户提到默认参数文件或配置文件中指定了该文件路径，在 helm 命令中使用 `-f <路径>`。
