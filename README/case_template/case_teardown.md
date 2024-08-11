# 测试用例模板介绍

## 用例模板 - 后置

### teardown - 公共参数 ***必填**

| 参数名                              | 描述                         | 示例                                                     | 是否必填     | 数据类型 |
|----------------------------------|----------------------------|--------------------------------------------------------|----------|------|
| teardown                         | 公共参数                       |                                                        | **True** |      |
| case_id                          | 自定义命名断言的字段                 | [`code`,`question_counts`,`data`,`username`,`do_time`] | **True** | str  |
| [`param_prepare`,`send_request`] | 通过请求                       | [`SQL`]                                                | *False*  | bool |
| jsonpath                         | 自定义命名断言的字段(实际值)            | [`$.times`,`$.data.username`,`$.data[1].id`]           | **True** | str  |
| dependent_type                   | 依赖类型                       | [`self_response`,`request`,`response`,`cache`]         | **True** | list |
| set_cache                        | 设置缓存                       |                                                        | **True** | str  |
| replace_key                      | 通过relace_key 去替换 请求用例 中的参数 | $.data.applyId                                         | **True** | str  |

## 完整示例

---

### 如果我们跳过用添加品牌接口，数据库会生成全新的ID，此时我们需要调用品牌列表接口拿到最新的ID，然后进行删除操作

```yaml
teardown:
  # 查看品牌审核列表，获取品牌的apply_id
  - case_id: query_apply_list_01
    # 注意这里我们是先发送请求，在拿到自己响应的内容，因此我们这个字段需要写 param_prepare
    param_prepare:
      # 因为是获取品牌列表接口的响应内容，我们dependent_type需要写成 self_response
      - dependent_type: self_response
        # 通过jsonpath的方法，获取query_apply_list_01这个接口的响应内容
        jsonpath: $.data.data.[0].applyId
        # 将内容存入缓存，这个是自定义的缓存名称
        set_cache: test_brand_apply_initiate_apply_01_applyId

        # 支持同时存多个数据，只会发送一次请求
      - dependent_type: self_response
        jsonpath: $.data.data.[0].brandName
        set_cache: test_brand_apply_initiate_apply_01_brandName
  # 删除
  - case_id: delete_01
    # 删除的话，我们是直接发送请求的，因此我们这里写 send_request
    send_request:
      # 我们上方已经拿到了ID，并且将ID存入缓存中，因此这里依赖数据的类型为cache，直接从缓存中提取
      - dependent_type: cache
        # 这个是缓存名称
        cache_data: test_brand_apply_initiate_apply_01_applyId
        # 通过relace_key 去替换 delete_01 中的 applyID参数
        replace_key: $.data.applyId
```

---

### 直接使用当前接口返回的ID删除

```yaml
teardown:
  - case_id: process_apply_01
    # 同样这么写 send_request
    send_request:
      # 这里我们从响应中获取  也可以是 request 中获取
      - dependent_type: response
        # 通过jsonpath的方式，获取响应的内容
        jsonpath: $.data.id
        # 使用replace_key进行替换, process_apply_01用例 中的ID
        replace_key: $.data.applyId  
```

---

### 或者直接使用SQL删除

```yaml
teardown_sql:
  - delete * from xxx - delete * from xxx
```