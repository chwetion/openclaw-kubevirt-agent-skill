# vmtemplate Helm Chart 参数参考

来源：https://github.com/chwetion/vmtemplate

## 参数列表

| 参数 | 说明 | 默认值 | 示例 |
|------|------|--------|------|
| `osTemplate` | 操作系统容器镜像地址 | `registry.cn-hangzhou.aliyuncs.com/amanises/vm-centos7:2009-amd64-minimized` | `registry.cn-hangzhou.aliyuncs.com/amanises/rockylinux:8.10-amd64-minimized` |
| `compute.cpu` | CPU 核心数 | `4` | `8` |
| `compute.memory` | 内存大小（带单位） | `8Gi` | `16Gi` |
| `disk.system.storageClass` | 系统盘 StorageClass | `longhorn` | `longhorn-fast-ssd` |
| `disk.system.size` | 系统盘大小 | `100Gi` | `150Gi` |
| `disk.system.volumeMode` | 系统盘卷模式 | `Filesystem` | `Block` |
| `disk.extends` | 额外数据盘列表 | `[]` | 见下方 |
| `network.switch` | Kube-OVN 逻辑交换机（子网名称） | `default` | `underlay-200` |
| `network.default.network` | Multus 网络附件定义（命名空间/名称） | `default/ovn` | `default/ovn` |
| `network.default.ipv4` | 静态 IPv4 地址 | `192.168.200.100` | `192.168.200.5` |

## 扩展数据盘

`disk.extends` 中的每一项包含：
- `storageClass`：StorageClass 名称
- `size`：磁盘大小（带单位，如 `300Gi`）
- `volumeMode`：`Filesystem` 或 `Block`

### Helm CLI 中设置扩展盘的语法

```bash
--set disk.extends[0].storageClass=longhorn-fast-ssd \
--set disk.extends[0].size=300Gi \
--set disk.extends[0].volumeMode=Filesystem
```

多块数据盘：
```bash
--set disk.extends[0].storageClass=longhorn \
--set disk.extends[0].size=200Gi \
--set disk.extends[0].volumeMode=Filesystem \
--set disk.extends[1].storageClass=longhorn \
--set disk.extends[1].size=300Gi \
--set disk.extends[1].volumeMode=Filesystem
```

## 生成的 Kubernetes 资源

Chart 会创建以下资源：
1. **VirtualMachine**（`kubevirt.io/v1`）— 名称为 `{release-name}`
2. **DataVolume**（`cdi.kubevirt.io/v1beta1`）系统盘 — 名称为 `{release-name}-system-disk`，通过 CDI 从容器镜像导入
3. **DataVolume** 扩展盘 — 每块扩展盘名称为 `{release-name}-extend-disk{索引}`，创建为空白卷

## Helm 命令模板

### 使用默认参数文件
```bash
helm upgrade -i {release-name} {chart-path} \
  -f default-values.yaml \
  --set network.default.ipv4={ip} \
  --set compute.cpu={cpu} \
  --set compute.memory={memory}Gi \
  --set disk.system.size={size}Gi \
  --set disk.system.storageClass={sc} \
  --set disk.system.volumeMode=Filesystem \
  --set osTemplate={镜像地址}
```

### 包含数据盘
为每块数据盘追加：
```bash
  --set disk.extends[{i}].storageClass={sc} \
  --set disk.extends[{i}].size={size}Gi \
  --set disk.extends[{i}].volumeMode=Filesystem
```

## 自然语言映射表

用户常见表达与对应参数的转换关系：

| 用户表达 | 对应参数 |
|----------|----------|
| "4c8g" 或 "4核8G" | `compute.cpu=4 compute.memory=8Gi` |
| "8c16g" 或 "8核16G" | `compute.cpu=8 compute.memory=16Gi` |
| "系统盘 100G" | `disk.system.size=100Gi` |
| "额外 300G 数据盘" 或 "加一块 300G 的盘" | `disk.extends[0].size=300Gi` |
| "rocky 8.10" 或 "rocky 8" | 通过集群配置文件 `os_templates` 解析 |
| "快速存储" / "ssd" / "fast" | 通过集群配置文件 `storage_classes.fast` 解析 |
| "普通存储" / "标准存储" | 通过集群配置文件 `storage_classes.standard` 解析 |
