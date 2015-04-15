<h2>接口列表</h2>
1. 注册通行证账号

输入参数：

参数名 | 参数全称  | 可否为空 | 参数类型 | 参数描述
------|----------|---------|---------|----
ppt   | passport | 是      | string  | 通行证账号
mobile| mobile   | 否      | string  | 注册手机号
email | email    | 是      | string  | 注册邮箱
pwd   | password | 是      | string  | 密码（明文）
type  | type     | 是      | int     | 注册来源，1：官网 2：手机APP 3：第三方引入

调用示例:

`http://api.petcastle.com/passport/regist.json?mobile=15001371918&sign=FQWERFFSDFAE`

返回结果示例:

`{"e":{"code":0, "provider":"passport", "desc":""},"cost":0.002}`

输出参数:

参数名   | 参数类型  | 参数描述
--------|----------|--------
|e.code |int       |错误码    
|cost   |float     |接口执行时间 

1. 修改密码

1. 账号密码验证（登录）