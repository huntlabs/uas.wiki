Welcome to the uas wiki!

1. 应用通过http://passport.dlangchina.com/get_token?appid=1000&secret=abc&request_time=312421423&sign=akjfaerqwklwreqwerq31da   的形式获取token，签名为形式小写md5(appid+md5(request_time+secret)),token有效期为2小时,之后可以通过 http://passport.dlangchina.com/refresh_token?appid=1000&secret=abc&token=Token&refresh_token=refresh_token 来更新token
2. 用户请求应用，重定向到http://passport.dlangchina.com/validate?appid=1000&token=token&service=test&callback=http://test.com/postvalidate ,用户注册或登录成功后被uas服务器重定向到callback地址，携带st,如 http://test.com/postvalidate?st=C9130ACA84F05551D82C1B062463D05D
3. 应用请求 http://passport.dlangchina.com/servicevalidate?appid=1000&token=token&service=test&st=ST 来验证st的有效性，如果验证成功，返回携带用户信息的值，否则返回无效信息
4. 验证st成功后，应用构造自己的cookie和session，之后应用根据自身的cookie来判断用户的登录状态