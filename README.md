# 街区施工占道的参数化工序编译

资料使用合成的整点和网格位置。时间与位置均为左闭右开，occupy 的范围不可与同时间要求保持的 access 重叠。同一 bay 可在时间相接时交接。start 已执行，confirm_clear 则确认已解除占用。 configure 的 finish 起点由计划选定。部分发令只覆盖有充分通行条件的区段。delay 延长已开工占用，直至明确或收到解除。

资料目录 inputs 包含 work.zone、street.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
