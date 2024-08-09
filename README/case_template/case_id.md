# 测试用例模板介绍

## 用例模板 - 用例ID （唯一ID）

### CASE_ID - 用例ID ***必填**

```text
特别说明：用例ID唯一，具有易读性，通常跟着开发的接口走并加以序号或者描述。
如果开发的接口为： /finance/v3/product/purchase
示例【1】序列：finance_v3_product_purchase_01
示例【2】基本描述：finance_v3_product_purchase_success
示例【3】基本描述：finance_v3_product_purchase_error
```

| 参数名         | 描述                       | 示例                                                                                                          | 是否必填      | 数据类型 |
|-------------|--------------------------|-------------------------------------------------------------------------------------------------------------|-----------|------|
| detail      | 用例描述                     | `购买理财接口 - 成功购买` <br> `购买理财接口 - 失败的请求`<br> `购买理财接口 - 先失败再购买`                                                 | **True**  | str  |
| host        | 服务器域名/IP 在配置文件中，直接使用变量即可 | `${{host()}}`<br> `http://192.168.10.1`                                                                     | **True**  | str  |
| url         | 接口地址                     | `/finance/v3/product/purchase`  `/collect/deletetool/$cache{product_id}`                                    | **True**  | str  |
| method      | 请求方式                     | `GET`/`POST`/`DELETE`/`PUT`/`PATCH`/`HEAD`/`OPTION`                                                         | **True**  | str  |
| is_run      | 是否执行,默认为True             | `True` /  `False`                                                                                           | **True**  | bool |
| headers     | 请求头                      | token: ***$cache{pc_token}***  <br>   language: ***${{get_language()}}***                                   | **False** | str  |
| requestType | 请求数据类型                   | ***params*** : 参数拼接在url中 <br>  ***json*** : 数据类型为JSON格式 <br>***data*** : 以字典的形式发送请求 <br>***file*** : 上传文件接口 | **True**  | str  |
| data        | 请求参数                     | ***见下方示例***                                                                                                 | **False** | list |

## 完整示例

---

### 使用手机号登录接口成功的用例

```yaml
member_phone_login_success:
  detail: 使用手机号登录接口成功的用例
  host: ${{host()}}
  url: /member/index/member/phone/login
  method: POST
  headers:
    language: en
  #    Content-Type: multipart/form-test_data;
  # 请求的数据，是 params 还是 json、或者file、test_data
  requestType: json
  # 是否执行，空或者 true 都会执行
  is_run:
  # 普通参数示例
  data:
    username: 13344445555
    password: aa123456
    code: 123456
```
---

### 使用手机号登录接口失败的用例（密码错误）

```yaml
member_phone_login_password_error:
  detail: 使用手机号登录接口失败的用例（密码错误）
  host: ${{host()}}
  url: /member/index/member/phone/login
  method: POST
  headers:
    language: en
  #    Content-Type: multipart/form-test_data;
  # 请求的数据，是 params 还是 json、或者file、test_data
  requestType: json
  # 是否执行，空或者 true 都会执行
  is_run:
  # 普通参数示例
  data:
    username: 13344445555
    password: aa000123131
    code: 123456
```
---
### 上传头像接口成功的示例
```yaml
member_index_headimg_upload_success:
  detail: 上传头像接口成功
  host: ${{host()}}
  url: /member/index/headimg/upload
  method: POST
  headers:
    x-api-key: $cache{app_0001_api_key}
    language: en
  #    Content-Type: multipart/form-test_data;
  # 请求的数据，是 params 还是 json、或者file、test_data
  requestType: json
  # 是否执行，空或者 true 都会执行
  is_run:
  # 上传参数示例
  data:
    file:
      # 文件请存放在 ./files 目录下
      files: test.png
    params:
      # 接口其他请求参数
      upload: 0
```

## 是否使用数据依赖

| 参数名                  | 描述                                                                       | 示例                | 是否必填     | 数据类型 |
|----------------------|--------------------------------------------------------------------------|-------------------|----------|------|
| dependence_case      | 是否需要依赖<br>需要：`dependence_case_data` 必填<br>不需要：`dependence_case_data` 可省略 | `True` /  `False` | **True** | bool |
| dependence_case_data | 依赖数据                                                                     | ***见下方示例***       | *False*  | list |

#### dependence_case_data 字段介绍

| 参数名            | 描述                                        | 示例                                                                                               | 是否必填     | 数据类型 |
|----------------|-------------------------------------------|--------------------------------------------------------------------------------------------------|----------|------|
| case_id        | 依赖的`CASE_ID`                              | `self`:如果依赖为SQL数据则不需要发送请求，`case_id` 需要写`self` <br>`finance_v3_product_purchase_success` :一个普通的用例 | **True** | bool |
| dependent_type | 依赖类型                                      | `request`:依赖请求数据<br>`response`：依赖返回数据<br>`sqlData`:依赖SQL查询数据                                     | **True** | str  |
| jsonpath       | 提取依赖内容                                    | 提取`request` `response` 内容方法：`$.key.[index].key`<br>提取SQL查询结果方法：`$.[index].field_name`            | **True** | str  |
| replace_key    | 使用`JSONPATH`替换依赖请求中的某个参数                  | `$.key.key`                                                                                      | *False*  | str  |
| set_cache      | 将内容存入缓存，这个是自定义的缓存名称***注意唯一性否则Cache内容会覆盖** | `my_cache_name`  `cache_purchase_success_product_id`                                             | *False*  | str  |

#### dependence_case_data 依赖数据示例

##### 不使用依赖

```yaml
 dependence_case: False
 dependence_case_data:
```

##### 使用发送短信接口返回的验证码字段

```yaml
dependence_case: True
dependence_case_data:
  - case_id: send_sms_code_01
    dependent_data:
      - dependent_type: response
        jsonpath: $.code
        set_cache: login_02_v_code
```

##### 需要同一个接口的多个数据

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

##### 依赖SQL数据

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

##### 依赖当前请求的数据

`@注意 这是特殊用法`

```yaml
current_request_set_cache:
  # 1、response 从响应中提取内容  2、request从请求中提取内容
  - type: response
    jsonpath: $.data.data.[0].id
    # 自定义的缓存名称
    name: test_query_shop_brand_list_02_id
```