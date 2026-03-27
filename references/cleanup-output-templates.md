# Cleanup Output Templates (Chinese)

## Analysis-Only Response

Use this when user asks to scan/analyze without immediate deletion.

```text
磁盘空间分析结果（仅分析）

1) 当前磁盘概况
- 根分区容量/已用/可用：<填入数据>

2) 主要占用来源
- <目录或类别 A>: <大小>
- <目录或类别 B>: <大小>
- <目录或类别 C>: <大小>

3) 可清理候选项（风险分级）
- 低风险：<缓存/日志/安装包等>
- 中风险：<优化类动作>
- 高风险：<卸载/批量清理动作>

4) 建议下一步（安全优先）
- `mo clean --dry-run`
- `mo installer --dry-run`
- 如需卸载软件：`mo uninstall --dry-run`
```

## Destructive Confirmation Response

Use this right before real deletion.

```text
已完成预演（dry-run），请确认是否执行真实清理：

执行前建议：先完成 Time Machine 备份或等效快照。

- 计划命令：<命令>
- 影响范围：<文件/应用类别>
- 预计释放：<空间>
- 回滚方式：<可回收站/不可回滚说明>

请回复："确认执行" 或 "取消"。
```

## Post-Cleanup Summary Response

Use this after cleanup finished.

```text
清理完成

1) 执行摘要
- 已执行：<命令列表>
- 执行时间：<时间>

2) 空间变化
- 清理前可用：<值>
- 清理后可用：<值>
- 净释放空间：<值>

3) 实际清理内容
- <项 1>
- <项 2>

4) 未执行项与原因
- <项>: <原因>

5) 后续建议
- <建议 1>
- <建议 2>
```
