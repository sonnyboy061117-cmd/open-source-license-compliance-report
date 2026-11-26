# Apache Commons Lang 开源许可合规扫描报告

《开源创新思维》第七周作业。选择 Apache Commons Lang 作为 Apache 社区项目，使用 ScanCode Toolkit 32.5.0 完成许可证、版权、包信息、文件信息和依赖关系扫描，并对结果进行人工复核与风险分析。

## 作业内容

- 项目介绍与扫描范围
- ScanCode Toolkit 安装过程和问题处理
- 工具输出的检测报告
- 异常项、许可证风险和合规建议

## 主要结论

- 扫描范围：735 个文件、73 个目录、10.74 MB
- 项目声明许可证：Apache-2.0
- 许可证清晰度：100
- 724 个文件识别到许可证，其中 721 个仅识别为 Apache-2.0
- 11 个文件未识别许可证，需要结合仓库顶层 LICENSE/NOTICE 和来源信息人工确认
- 1 个历史 HTML 报告同时命中 Apache-2.0 与 Apache-1.1，列为中等优先级复核项
- 7 项依赖均为 test 范围、非运行时且可选
- 扫描过程：0 error / 0 warning

## 目录

- `report/f250118-f25015214-余文婷-作业1.docx`：课程模板版 Word 报告，共 4 页
- `report/f250118-f25015214-余文婷-作业1.pdf`：便于预览的 PDF 版
- `scan-results/scancode-commons-lang.json`：完整、结构化的 ScanCode 原始结果
- `scan-results/scancode-commons-lang.html`：ScanCode HTML 浏览报告

## 扫描对象与命令

- Apache Commons Lang commit：`dfc6c4c946c9101851b5050a89e49222ac24dfa3`
- 扫描日期：2026-11-26

```text
scancode.bat --license --copyright --package --info --classify --summary -n 2 \
  --json-pp scancode-commons-lang.json \
  --html scancode-commons-lang.html commons-lang-scan
```

## 提交前提醒

报告封面的姓名、学号、班级目前保留为“待填写”，请在正式交作业前补充个人信息，并按老师要求修改文件名。

## 参考

- [Apache Commons Lang](https://github.com/apache/commons-lang)
- [ScanCode Toolkit](https://github.com/aboutcode-org/scancode-toolkit)


