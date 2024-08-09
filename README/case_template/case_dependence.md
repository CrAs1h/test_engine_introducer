# 测试用例模板介绍

## 用例模板 - 数据依赖的使用

### 是否使用数据依赖

| 参数名                  | 描述                                                                       | 示例                | 是否必填     | 数据类型 |
|----------------------|--------------------------------------------------------------------------|-------------------|----------|------|
| dependence_case      | 是否需要依赖<br>需要：`dependence_case_data` 必填<br>不需要：`dependence_case_data` 可省略 | `True` /  `False` | **True** | bool |
| dependence_case_data | 依赖数据                                                                     | ***见下方示例***       | *False*  | list |

### dependence_case_data 字段介绍

| 参数名            | 描述                                        | 示例                                                                                               | 是否必填     | 数据类型 |
|----------------|-------------------------------------------|--------------------------------------------------------------------------------------------------|----------|------|
| case_id        | 依赖的`CASE_ID`                              | `self`:如果依赖为SQL数据则不需要发送请求，`case_id` 需要写`self` <br>`finance_v3_product_purchase_success` :一个普通的用例 | **True** | bool |
| dependent_type | 依赖类型                                      | `request`:依赖请求数据<br>`response`：依赖返回数据<br>`sqlData`:依赖SQL查询数据                                     | **True** | str  |
| jsonpath       | 提取依赖内容                                    | 提取`request` `response` 内容方法：`$.key.[index].key`<br>提取SQL查询结果方法：`$.[index].field_name`            | **True** | str  |
| replace_key    | 使用`JSONPATH`替换依赖请求中的某个参数                  | `$.key.key`                                                                                      | *False*  | str  |
| set_cache      | 将内容存入缓存，这个是自定义的缓存名称***注意唯一性否则Cache内容会覆盖** | `my_cache_name`  `cache_purchase_success_product_id`                                             | *False*  | str  |


## 完整示例

---

### 不使用依赖

```yaml
dependence_case: False
dependence_case_data:
```
---

### 使用发送短信接口返回的验证码字段

```yaml
dependence_case: True
dependence_case_data:
  - case_id: send_sms_code_01
    dependent_data:
      - dependent_type: response
        jsonpath: $.code
        set_cache: login_02_v_code
```
---

### 需要同一个接口的多个数据

```yaml
dependence_case: True
dependence_case_data:
  - case_id: send_sms_code_01
    dependent_data:
      # 提取接口响应的code码
      - dependent_type: response
        jsonpath: $.code
        # 写入缓存
        set_cache: v_code
      # 提取接口响应的accessToken
      - dependent_type: response
        jsonpath: $.data.accessToken
        set_cache: accessToken  
```
---
### 依赖SQL数据

`注意@ 需要配合setup_sql 使用`

```yaml
dependence_case: True
# 依赖的数据
dependence_case_data:
  - case_id: self
    dependent_data:
      - dependent_type: sqlData
        jsonpath: $.username
        set_cache: username
# 请为没有名字的字段设置别名 sum(xx) as xxx / a.name as name
setup_sql:
  - SELECT * FROM test_obp_user.user_biz_info where user_id = '300000405'
```
---
### 依赖当前请求的数据

`@注意 这是特殊用法`

```yaml
current_request_set_cache:
  # 1、response 从响应中提取内容  2、request从请求中提取内容
  - type: response
    jsonpath: $.data.data.[0].id
    # 自定义的缓存名称
    name: test_query_shop_brand_list_02_id
```
---