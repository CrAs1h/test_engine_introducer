# TEST ENGINE

---

## 框架介绍

```
通过填写测试用例模板由测试框架根据模板自动生成测试代码，
从而完成接口测试用例前置条件、接口依赖数据获取、接口请求、断言、测试用例后置处理等一系列操作
让 0 代码基础的测试人员能够完成接口自动化的全过程
```

## 框架技术栈

```text
Python接口自动化：Python + PyTest + Allure + YAML模板 + PyMysql + Requests
测试用例管理平台接口：Flask + SqlAlchemy + Mysql
测试用例管理平台：Vue.js + ElementPlus
```
## 管理平台功能介绍
```
由于如果是单纯的填写测试模板进行接口测试，工作可能有点繁琐，所以讲测试模板进行可视化的编辑，提高工作效率；再者标签功能可以快速定位本次业务的改动涉及到的接口与用例；
```
### 功能框架

```text
├── 登录                                   
├── 首页                                  
├── 接口管理                              
│   ├── 接口管理                            // 用于管理所有服务的接口
│   └── 接口配置                            // 如通用的接口环境配置
├── 用例管理                                 
│   └── 用例模板                            // 将YAML 的配置文件进行可视化管理
├── 接口管理                                // 用于管理所有服务的接口
│   ├── 接口管理                            // 公共配置(环境配置、数据库配置、通知等)
│   └── 接口配置                            // 环境路径存放区域
├── 模拟请求测试                            // 用于管理所有服务的接口
│   ├── 模拟接口管理                        // 配置MOCK测试接口
│   └── 模拟请求记录                        // MOCK测试接口的请求记录
├── 接口管理                                // 用于管理所有服务的接口
│   ├── 接口管理                            // 公共配置(环境配置、数据库配置、通知等)
│   └── 接口配置                            // 环境路径存放区域
├── 全局配置                                // 用于管理所有服务的接口
│   ├── 标签管理                            // 用语快速定位测试用例设计的接口
│   └── 服务管理                            // 用于区分接口所属服务

```

### 功能截图

> ![avatar](./README/images/api.png)
> ![avatar](./README/images/mock.png)
> ![avatar](./README/images/mock_list.png)
> ![avatar](./README/images/setting.png)



## Python运行环境

- Python < 3.9.x  `版本不匹配可能导致依赖不兼容`
- Jdk 1.7 - 1.9
- Allure 2.9.45

## 基本目录结构

```text
├── cache                                   // 存放文件缓存包含文件缓存和脚本运行缓存
├── common                                  // 配置
│   ├── config.yaml                         // 公共配置(环境配置、数据库配置、通知等)
│   ├── user.yaml                           // 测试脚本需要用到的账号
│   └── setting.py                          // 环境路径存放区域
├── data                                    // 脚本代理录制自动生成的测试用例存放目录
├── files                                   // 上传文件接口所需的文件存放区域以及其他文件
├── logs                                    // 分级日志文件库
├── locust_case                             // Locust 性能测试脚本
├── report                                  // 测试报告
├── test_case                               // 自动生成的测试用例代码（无需手动手改任何脚本）
├── test_data                               // 测试用例YMAL模板存放目录
├── utils                                   // 工具类
│   ├── allure                              // allure 报告的封装
│   ├── assertion                           // 断言工具类
│   ├── cache_process                       // 缓存处理
│   ├── context_function                    // 用例常用方法
│   ├── database                            // 数据库类操作方法包含redis\mysql\impala\mongo\redshift等
│   ├── logging                             // 日志存放目录
│   ├── notify                              // 钉钉、飞书、邮件通知类
│   ├── other                               // 枚举类、JSONPATH提取等
│   ├── context_function                    // 用例常用方法
│   ├── read_files_tools                    // 自动生成测试用例、用例提取、yaml文件操作类
│   ├── requests_tools                      // 前置、后置、依赖获取、网络请求等方法
│   ├── read_files_tools                    // 自动生成测试用例、用例提取、yaml文件操作类
│   └── recording                           // 代理录制和SWAGGER自动转测试模板脚本
├── .gitignore                              // 忽略的文件  
├── README.md                      
├── requirements.txt                        // 项目依赖
├── pytest.ini                              // PYTEST配置文件
└── run.py                                  // 运行入口  
```

## 项目安装教程

### 系统环境安装

- [Windows搭建Python教程] (http://c.biancheng.net/view/4161.html)
- [JDK的最详细的安装教程] (https://www.cnblogs.com/zll-wyf/p/15095664.html)
- [allure的安装及配置] (https://blog.csdn.net/m0_49225959/article/details/117194318)

### 项目依赖安装

1. Windows安装虚拟环境  `pip install virtualenvwrapper-win`
2. 创建虚拟环境  `mkvirtualenv test_engine`
3. Pycharm配置应用虚拟环境  `c:\user\[User]\Envs\test_engine\Script\python.exe`
4. 重启Pycharm `workon test_engine`  进入虚拟环境
5. 安装项目依赖包  `pip install -r requirements.txt`

### 安装依赖常见问题

> ###### 安装 demjson 报错 （后续会清除这个包）
> `error in demjson setup command: use_2to3 is invalid.`
> ###### 解决方法
> `降级后重新安装` `pip install --upgrade setuptools==57.5.0`

> ###### 无法下载 / 下载出错
> * 使用国内镜像源`pip install [包名]==1.8.1 -i https://mirrors.aliyun.com/pypi/simple/`
> * 或从[ 这里 ](https://www.lfd.uci.edu/~gohlke/pythonlibs/)自行下载包后安装

## 执行方法

* 生成测试用例：`python ./utils/read_files_tools/case_automatic_control.py`
* 运行所有测试用例：`python ./run.py`

## 基础功能用法

1. [测试用例模板介绍 - 通用配置](./README/case_template/case_common.md)
2. [测试用例模板介绍 - 用例基础配置](./README/case_template/case_id.md)
3. [测试用例模板介绍 - 用例的依赖](./README/case_template/case_dependence.md)
4. [测试用例模板介绍 - 用例的断言](./README/case_template/case_assert.md)
5. [测试用例模板介绍 - 清理测试数据](./README/case_template/case_teardown.md)
6. [测试用例支持方法字典表](./README/Founction.md)
7. [测试用例缓存介绍](./README/Cache.md)

## 其他介绍

1. [Pytest基础介绍-1](https://geek-docs.com/python/python-pytest/t_lib_100_pytest_index.html)
2. [Pytest基础介绍-2](https://zhuanlan.zhihu.com/p/645829263)
3. [YAML语法介绍](https://blog.csdn.net/qq_39208536/article/details/101210786)
