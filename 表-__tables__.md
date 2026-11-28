# 表-__tables__

总登记表：告诉导表工具「有哪些表、用哪个 Excel 文件、记录类叫什么」。

文件：`tables/Data/__tables__.xlsx`。目前只有表头、没有数据行（表由 `#模块.表名.xlsx` 的文件名自动识别）。共享文件，只能追加。

| 列 | 意思 |
|---|---|
| `full_name` | 全名（包含模块和名字） |
| `value_type` | 记录类名 |
| `read_schema_from_file` | false 取已有定义，true 从 Excel 标题头和属性栏读取定义 |
| `input` | 文件列表，可以多个，逗号分隔 |
| `index` | 表主键字段；为空自动取记录类第一个字段 |
| `mode` | one / map / list，为空自动为 map |
| `group` | c / s / e，可多个；空 = 属于所有分组 |
| `comment` | 注释 |
| `output` | 输出文件名，默认 `<module>_<name>.<suffix>` |

## 相关

- [[改表指南]]
- [[术语表]]
