# 接口文档## 

##1,获取短信验证码接口 ##  
http://security.zuhaoche.cn/api/service/captcha
**方式post**
**参数mobile=**
**返回值success:  值为1，成功。2，失败**


##2，登录检查接口
http://security.zuhaoche.cn/api/service/check_captcha
*方式post
参数1 mobile=手机号码  
参数2 code=手机验证码
*返回成功状态 
{
  'success' => 1, 
  'msg' => '登录成功', 
  'token'=>返回的token,
  'status'=>0,//'success'=>0, '未提交认证';'success'=>1, '等待审核';'success'=>2,'审核通过';'success'=>3,'审核失败'
}
*返回失败状态 
{
  'success' => 2, 'msg' => '验证码和和手机号码不匹配'
}