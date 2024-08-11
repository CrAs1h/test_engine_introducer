# 测试用例模板介绍

## 用例模板 - 数据依赖的使用

### 依赖的使用原理

```text
接口依赖：将指定的测试用例执行后，通过写入缓存的方式，让其他用例可以取得对应的返回数据。
SQL依赖：在执行用例前，先会执行SQL 得到结果后可以直接获取，注意如果是SQL 依赖一定要为结果集的字段进行别名
```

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

### 使用发送短信接口返回的验证码（code）字段，并写入缓存

```yaml
dependence_case: True
dependence_case_data:
  - case_id: send_sms_code_01
    dependent_data:
      - dependent_type: response
        jsonpath: $.code
        set_cache: cache_sms_code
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
        set_cache: cache_sms_code
      # 提取接口响应的accessToken
      - dependent_type: response
        jsonpath: $.data.accessToken
        set_cache: cache_sms_token
```

---

### 需要多个接口的多个数据

```yaml
dependence_case: True
dependence_case_data:
  #  第一个接口
  - case_id: send_sms_code_01
    dependent_data:
      - dependent_type: response
        jsonpath: $.code
        set_cache: cache_sms_code
  #  第二个接口
  - case_id: send_sms_code_02
    dependent_data:
      - dependent_type: response
        jsonpath: $.code
        set_cache: cache_sms_code
```

### 请求的参数需要返回值作为路径

```yaml
collect_delete_tool_01:
  host: ${{host()}}
  #    如下
  url: /lg/collect/deletetool/json/$cache{collect_delete_tool_01_id}
  method: POST
  detail: 正常删除收藏网站
  headers:
    Content-Type: multipart/form-data;
    # 这里cookie的值，写的是存入缓存的名称
    cookie: $cache{login_cookie}
  # 请求的数据，是 params 还是 json、或者file、data
  requestType: None
  # 是否执行，空或者 true 都会执行
  is_run:
  data:
  dependence_case: True
  # 依赖的数据
  dependence_case_data:
    - case_id: collect_addtool_01
      dependent_data:
        - dependent_type: response
          jsonpath: $.data.id
          set_cache: collect_delete_tool_01_id
```

### 依赖SQL数据

`注意@ 需要配合setup_sql 使用`

```yaml
dependence_case: True
# 依赖的数据
dependence_case_data:
  #  为了区分这边一定要写SELF
  - case_id: self
    dependent_data:
      - dependent_type: sqlData
        jsonpath: $.username
        set_cache: username
# 请为没有名字的字段设置别名 sum(xx) as xxx / a.name as name
setup_sql:
  #  返回格式 {“username” : "xx"}
  - SELECT * FROM test_obp_user.user_biz_info where user_id = '300000405'
```

---

### 依赖当前请求的数据，可用于将当前数据缓存或者直接使用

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