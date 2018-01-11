
回调地址
所有回调都用一个统一的回调url
请求方式
POST
输入参数说明
参数默认采用x-www-form-urlencoded的形式编码。如果参数值是一个对象，则默认做json编码转成String。
示例如下：
key=value&key1=value1....
输出参数说明
采用json的编码格式

输出参数说明
采用json的编码格式
其他说明
所有回调会做必要的有限次数的重试（请求渠道非200错误重试10次，请求渠道异常重试5次），然并不保证回调100%成功
回调接口都要保证幂等

业务说明
因为sku的库存价格状态的变动。冰冰购需要把这个主动操作推送给渠道。渠道做相应处理。
输入


| 参数说明|	参数名|	类型|	是否必须|	描述 |
|方法名	|method	|String	|是	|值为 chuchujie.notification.product.stock|
|渠道的AppKey|	appKey|	String|	是	| |
|签名	|sign	|String	|是	| |
|请求时间戳|	timestamp|	String|	是	| |
|库存校准|skuCheck|	JSON字符串|	是	| |

输出
|参数说明	|参数名	|类型	|描述|
|状态码	|code	|int	| |
|失败原因|	msg	|String	| |
输出示例
  {
  "code": 200,
  "msg": ""
  }