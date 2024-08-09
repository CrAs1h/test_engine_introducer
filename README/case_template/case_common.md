# 测试用例模板介绍

## 用例模板 - 公共属性

### CASE_COMMON - 公共参数 ***必填**

| 参数名            | 描述                                      | 示例                                 | 是否必填     | 数据类型 |
|----------------|-----------------------------------------|------------------------------------|----------|------|
| allureEpic     | allure.epic装饰器中的内容，用于客户端划分              | [`ADMIN`,`APP`,`WEB`]              | **True** | str  |
| allureFeature  | allure.feature装饰器中的内容，用于服务划分            | [`member`,`account`,`user`,`base`] | **True** | str  |
| allureStory    | allure.story装饰器中的内容，用语区分常用业务            | [`订单`,`登录`,`会员账户`]                 | **True** | str  |
| allureSeverity | 用于区分用例等级`[1-5]`级，最高级为 **5** 不填默认为 **3** | 5                                  | *False*  | int  |

## 完整示例

---
### 为APP提供登录接口，接口来源于会员服务，这个接口比较重要因此为 5 级
```yaml
case_common:
  allureEpic: App
  allureFeature: member(会员服务)
  allureStory: 登录
  allureSeverity: 5
```
---
### 为admin提供列表查询接口，接口来源于理财服务，这个接口是后台的，且是一个列表接口等级为默认
```yaml
case_common:
  allureEpic: Admin
  allureFeature: finance(理财)
  allureStory: 理财
```
---