# DocuTable — PDF 表格解析核心引擎

从 [BankDataViz](https://github.com/wills/BankDataViz) v1.2-pre-extract 中独立出来的 PDF 表格提取库。

## 模块结构

```
src/docutable/
├── core/        → PDF 文本提取 + TableProcessor 表格结构重建 + Excel/JSON 导出
├── liteparse/   → liteparse 空间解析通道 + 表格区域检测 + 缓存管理
└── validator/   → 规则分类 + LLM 5维度验证 + 差异修复
```

## 安装

```bash
# 基础安装
pip install -e .

# 带所有可选依赖
pip install -e ".[all]"

# 只装特定依赖
pip install -e ".[fitz,openpyxl]"
```

## 使用示例

```python
# 仅核心提取
from docutable.core import PDFExtractor
ext = PDFExtractor()
results = ext.extract("report.pdf")

# 带 TableProcessor 重建
from docutable.core import TableProcessor, GapDetector
```

## 可选依赖

| Extra | 功能 | 包 |
|-------|------|-----|
| `fitz` | PyMuPDF 文本提取 | `PyMuPDF` |
| `sklearn` | K-Means 聚类列分析 | `scikit-learn` |
| `openpyxl` | Excel 导出 | `openpyxl` |
| `liteparse` | liteparse 空间解析 | `liteparse` |
