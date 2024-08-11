# 测试用例缓存介绍

## 基本介绍

> 缓存分为 ***文件缓存***   和 ***测试用例缓存***

### 文件缓存

> 存储在`./cache`目录下，文件明即`key`，文件内容即`value` <br>
> 创建方法：可以手动添加文件，或者使用.....要修改<br>
> 测试用例中使用：`set_cache`字段生成缓存

## 测试模板使用方法

> `$cache{cache_name}`

## 模板中设置缓存

```yaml
collect_delete_tool_01:
  dependence_case: True
  dependence_case_data:
    - case_id: collect_addtool_01
      dependent_data:
        - dependent_type: response
          jsonpath: $.data.id
          # 此处设置唯一的缓存名称
          set_cache: collect_delete_tool_01_id
```

## Python脚本中设置缓存

```python
# conftest.py
from utils.cache_process.cache_control import CacheHandler

CacheHandler.update_cache(cache_name='name', value='value')
```
