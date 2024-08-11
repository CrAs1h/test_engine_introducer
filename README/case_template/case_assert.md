# 测试用例模板介绍

## 用例模板 - 断言

### assert - 公共参数 ***必填**

| 参数名        | 描述              | 示例                                                     | 是否必填     | 数据类型 |
|------------|-----------------|--------------------------------------------------------|----------|------|
| assert     | 公共参数            |                                                        | **True** |      |
| name       | 自定义命名断言的字段      | [`code`,`question_counts`,`data`,`username`,`do_time`] | **True** | str  |
| AssertType | 断言类型（空为响应断言）    | [`SQL`]                                                | *False*  | bool |
| jsonpath   | 自定义命名断言的字段(实际值) | [`$.times`,`$.data.username`,`$.data[1].id`]           | **True** | str  |
| type       | 断言类型            | ***见下方示例***                                            | **True** | list |
| value      | 预期值             | [`12`,`200`,`XXX商品`]                                   | **True** | str  |

### 断言类型的枚举

| 断言类型         | 描述              | 示例  |
|--------------|-----------------|-----|
| ==           | 值相等             |     |
| lt           | 小于              |     |
| le           | 小于等于            |     |
| gt           | 大于              |     |
| ge           | 大于等于            |     |
| not_eq       | 不等于             |     |
| str_eq       | 字符串是否相等         |     |
| len_eq       | 长度大于            |     |
| len_ge       | 长度大于等于          |     |
| len_lt       | 长度小于            |     |
| len_le       | 长度小于等于          |     |
| contains     | 期望结果内容包含在实际结果之中 |     |
| contained_by | 实际结果是否包含在期望结果之中 |     |
| startswith   | 开头是否和预期结果内容相同   |     |
| endswith     | 结尾是否和预期结果内容相同   |     |

## 完整示例

---

### 断言接口返回值中的CODE 字段为200 {"code":200,"data":null,"message":"success"}

```yaml
assert:
  code:
    jsonpath: $.code
    type: ==
    value: 200
    # 断言接口响应时，可以为空
    AssertType:
```

---

### 通过SQL 断言

```yaml
  assert:
    question_counts:
      jsonpath: $.counts
      type: ==
      value: $.question_counts
      # 断言sql的时候，AssertType 的值需要填写成 SQL
      AssertType: SQL
  #  断言SQL
  sql:
    - select count(*) as question_counts from test_goods where shop_id = 515
```

---