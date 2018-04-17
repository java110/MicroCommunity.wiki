



中心服务文档v0.1
（release日期2018年）





编 写	jack wu	编写 时间	2018-04-09
审 核	审批人（职务）	审核 时间	yyyy-mm-dd
文档版本	v0.1 

java110团队版权所有
文档中的全部内容属java110团队所有，
未经允许，不可全部或部分发表、复制、使用于任何目的。




文档修订摘要

日期	修订号	描述	著者	审阅者	 日期
2018/04/09	0.1	文档初稿创建	 		
					
					
					
					
					
					
					
					
					
					
					
					
					



目录
二、 协议	2
1、 协议结构	2
2、 订单信息	2
3、 业务信息	3
4、数据格式约定	4
三、 表模型	4
1、 c_orders表模型	4
2、 c_orders_attrs表模型	5
3、 c_business表模型	6
4、 c_business_attrs表模型	6
5、 c_status表模型	7
6、 c_order_type表模型	7
7、 c_business_type表模型	7
8、 spec表模型	7
9、 c_route表模型	7
10、 c_query_sql表模型	7


一、系统流程图

1、外围系统调用
2、调用生成o_id b_id attr_id等
3、保存c_orders和属性数据
4、根据表c_route路由表获取业务类型及信息保存c_business数据及属性数据
5、订单和业务项保存后先调规则服务，将报文传给规则进行校验，如果校验失败，直接作废订单和业务项，返回外围系统失败，如果成功继续后面流程
6、根据在表c_route 表中配置的同步还是异步方式，先处理同步和seq小的业务项，然后调用报文重置逻辑修改json报文信息（主要是根据获取到的同步业务项返回值，修改其他业务项需要修改的值，如报文中有绑定卡信息，同时也有支付信息，首先需要将绑定卡信息设置为同步，先执行，将返回的值修改支付信息中的账号，然后进行支付）
7、异步的方式处理，则将消息发送到kafka平台，异步处理数据，等数据处理完成后，下游系统，发送kafaka通知消息，centerservice 服务需要接受并修改业务项状态，业务状态都完成了，修改订单状态，如果下游系统处理失败，同样通知centerservice 服务，centerservice 服务作废订单项和业务项，然后发送作废订单项kafka广播，下游系统作废数据（注这里作废成功与失败，不做处理，如果后期有问题，配置侦听失败的再次调用作废）。
8、如果c_route 表配置是查询的接口，则直接调用接口，不保存订单和业务项信息。


二、协议
1、协议结构
参数名称	约束	类型	长度	描述	取值说明
orders	1	string		订单信息	
business	?	string		业务信息	用于交互请求、应答的业务数据

2、订单信息
父节点　	参数名称	约束	类型	长度	描述	取值说明
   -	orders	1	-	-	订单信息	　
tcpcont	appid	1	string	10	外系统id，分配得到	　有中心服务平台生成提供
	transactionid	1	string	30	交易流水号	唯一的交易流水号。规则【appid+yyyymmddhh24miss +六位序列】100000000020180409224736000001
	userid	1	string	12	用户id	具体取值参考用户服务系统
	requesttime	1	string	14	请求时间	yyyymmddhh24misssss
	remark	?	string	200	备注	
	sign	1	string	32	签名字符串	transactionid+business节点内容+秘钥 md5签名，秘钥中心服务平台生成提供
	ordertypecd	1	string	4	订单类型	参考ordertype模型
	attrs	?	jsonarray	-	订单属性	
attrs	speccd	1	string	12	属性规格	参考spec模型
attrs	value	1	string	50	属性值	

3、业务信息
父节点　	参数名称	约束	类型	长度	描述	取值说明
   -	business	1	-	-	订单信息	　
tcpcont	servicecode	1	string	20	服务编码	　有中心服务平台提供（接口编码）
	servicename	1	string	50	服务名称	有中心服务平台提供（接口名）
	remark	1	string	200	备注	业务备注
	datas	1	jsonarray	14	业务数据	业务数据具体查看相关文档，如客户服务文档
	attrs	?	jsonarray	-	业务属性	
attrs	speccd	1	string	12	属性规格	参考spec模型
attrs	value	1	string	50	属性值	


4、数据格式约定
格式类型	格式符号	说明
约束	?	0..1
	*	0..n
	+	1..n
	1	1
类型	string,int……	

特别说明：
对于jsonarray类型节点，只要节点存在，下面至少要有一个jsonobject类型的节点。
对于jsonarray类型节点，其约束只有两种情况：?、1。

三、表模型
1、c_orders表模型
字段	是否空	类型	长度	描述	取值说明
o_id	否	varchar	18	订单id	系统自动生成
（10+yyyymmdd+八位序列）
app_id	否	varchar	10	外系统id	　
ext_transaction_id	否	varchar	30	交易流水号	对应于 transactionid
user_id	否	varchar	12	用户id	
request_time	否	Varchar	16	请求时间	
create_time	否	date		创建时间	系统自动生成
order_type_cd	否	varchar	4	订单类型	参考c_order_type表
finish_time	是	date		完成时间	
remark	是	varchar	200	备注	
status_cd	否	varchar	2	数据状态	详细参考c_status表

2、c_orders_attrs表模型
字段	是否空	类型	长度	描述	取值说明
o_id	否	varchar	18	订单id	关联c_orders表o_id
attr_id	否	varchar	18	属性id	　系统自动生成
（11+yyyymmdd+八位序列）
spec_cd	否	varchar	12	规格id	参考spec表
value	否	varchar	50	属性值	
3、c_business表模型
字段	是否空	类型	长度	描述	取值说明
b_id	否	varchar	18	业务id	系统自动生成
（20+yyyymmdd+八位序列）
o_id	否	varchar	10	订单id	　关联c_orders表o_id
create_time	否	date		创建时间	系统自动生成
business_type_cd	否	varchar	4	业务项类型	参考c_business_type表
finish_time	是	date		完成时间	
remark	是	varchar	200	备注	
status_cd	否	varchar	2	数据状态	详细参考c_status表

4、c_business_attrs表模型
字段	是否空	类型	长度	描述	取值说明
b_id	否	varchar	18	订单id	关联c_business表b_id
attr_id	否	varchar	18	属性id	　系统自动生成
（21+yyyymmdd+八位序列）
spec_cd	否	varchar	12	规格id	参考spec表
value	否	varchar	50	属性值	
5、c_status字典表模型
字段	是否空	类型	长度	描述	取值说明
id	否	int		id	数据库自增
status_cd	否	varchar	4	状态	
name	否	varchar	50	名称	
description	是	varchar	200	描述	
create_time	否	date		创建时间	

6、c_order_type字典表模型
字段	是否空	类型	长度	描述	取值说明
id	否	int		id	数据库自增
order_type_cd	否	varchar	4	订单类型	查询-q，受理-d，还是其他类型
name	否	varchar	50	名称	
description	否	varchar	200	描述	
create_time	是	date		创建时间	

7、c_business_type字典表模型
字段	是否空	类型	长度	描述	取值说明
id	否	int	18	id	数据库自增
business_type_cd	否	varchar	4	业务项类型	对应servicecode
name	否	varchar	50	名称	
description	否	varchar	200	描述	
create_time	是	date		创建时间	

8、spec字典表模型
字段	是否空	类型	长度	描述	取值说明
id	否	int	18	id	数据库自增
spec_cd	否	varchar	10	规格类型	规格编码，从x00020001开始每次加一就可以(约定，x=10表示c_orders_attrs 中属性，x=11表示c_business_attrs 中的属性)
name	否	varchar	50	名称	
description	否	varchar	200	描述	
create_time	是	date		创建时间	

9、c_route表模型
字段	是否空	类型	长度	描述	取值说明
id	否	int		id	数据库自增
app_id	否	varchar	10	外部应用id	
service_id	否	Int		下游接口配置	c_invoke_interface表中查看
order_type_cd	否	varchar	4	订单类型	查看c_order_type字典表
invoke_limit_times	是	int		接口调用一分钟调用次数	
create_time	是	date		创建时间	
status_cd	否	varchar	2	数据状态	详细参考c_status表，0在用，1失效，2 表示下线（当组件调用服务超过限制时自动下线）
说明：
1、接口需要判断，当前业务项是否全部在c_route中配置了，如果存在没有配置，
全部都失败。
2、路由匹配是用 app_id service_code order_type_cd字段
3、接口 只能受理一种订单类型，business 中的数据要么全是查询，要么全是受理
10、c_service表模型
字段	是否空	类型	长度	描述	取值说明
service_id	否	int	18	id	数据库自增
service_code	否	varchar	50	服务编码	自定义，命名方式查询类query.+目标系统+.+业务名称
保存类 save.+目标系统+.+业务名称
修改类 modify.+目标系统+.+业务名称
删除类 remove.+目标系统+.+业务名称

例如：query.user.userinfo
save.user.adduserinfo
invoke_model	否	varchar	1	是否同步	1-同步方式
2-异步方式
business_type_cd	否	varchar	4	对应业务项类型	参考c_business_type表，注意只有在c_orders 表和c_business 表中保存数据时，才有用
name	否	varchar	50	服务名称	
seq	否	int		顺序	只有同步方式下根据seq从小到大调用接口
messageQueueName	是	Varchar	50	消息队里名称	只有异步时有用
url	否	varchar	200	目标地址	
method	是	varchar	50	方法	空 为http post
LOCAL_SERVICE 为调用本地服务
其他为webservice方式调用
timeout	否	int		超时时间	
retry_count	否	int		重试次数	
provide_app_id	否	varchar	10	提供方的 app_id	
create_time	是	date		创建时间	
status_cd	否	varchar	2	数据状态	详细参考c_status表，0在用，1失效

11、c_mapping表模型
字段	是否空	类型	长度	描述	取值说明
id	否	int		id	数据库自增
domain	否	varchar	50	域	自定义
name	否	varchar	50	名称	
key	否	varchar	100	key	
value	否	varchar	100	value	
remark	否	varchar	200	描述	
status_cd	否	varchar	1	数据状态	0表示在用，1表示失效
create_time	是	date		创建时间	

12、c_app表模型
字段	是否空	类型	长度	描述	取值说明
id	否	int		id	数据库自增
app_id	否	varchar	10	分配应用id	系统分配
name	否	varchar	50	名称	对应系统名称
security_code	否	varchar	64	签名码	sign签名时用
while_list_ip	是	varchar	200	白名单ip	多个之间用;隔开
black_list_ip	是	varchar	200	黑名单ip	多个之间用;隔开
remark	否	varchar	200	描述	
status_cd	否	varchar	1	数据状态	0表示在用，1表示失效
create_time	是	date		创建时间	


四、流程详细说明
1、根据app_id service_code 和 order_type_cd 到redis（对应这个表c_route）中查询报文中的服务是否存在，如果有一个不存在直接报错返回。
2、调用规则服务，业务规则校验，如果失败直接返回(这里加入开关需不需要调用规则)。
3、先处理同步的服务（seq 升序），调用每一个同步接口后，查看changejsonid是否为空，如果不为空，调服务编排处理（这里还没有想好，怎么搞，最好是写代码的方式搞，比较灵活，或者直接搞成一个服务也行）。
4、如果是同步方式，order_type_cd字段字段判断是否需要创建订单和业务项数据。
5、需要创建订单和业务项，则调用id生成服务生成主键（这里加入开关，如果开关是关闭状态则系统自己生成主键）。
6、从redis中获取（下游系统信息，c_invoke_interface）。
7、如果是同步方式，直接调用目标系统。
8、如果是异步方式，直接发送kafka消息。
9、如果是异步方式，kafka 监听修改状态消息，如果，下游处理失败，则作废订单和业务项数据，发送作废所有下游消息（这里传b_id 和o_id）。
五、外系统请求json协议模板
1、请求模板
{
	"orders": {
		"appId": "外系统id，分配得到",
		"transactionId": "100000000020180409224736000001",
		"userId": "用户Id",
		"orderTypeCd": "订单类型,查询,受理",
		"requestTime": "20180409224736",
		"remark":"备注",
		"sign": "这个服务是否要求md5签名",
		"attrs": [{
			"specCd": "配置的字段id",
			"value": "具体值"
		}]
	},
	"business": [{
		"serviceCode": "querycustinfo",
		"serviceName": "查询客户",
		"remark": "备注",
		"datas": [{
			//这里是具体业务
		}],
		"attrs": [{
			"specCd": "配置的字段id",
			"value": "具体值"
		}]
	}]
}

2、返回模板
{
  "orders": {
    "transactionId": "100000000020180409224736000001",
    "responseTime": "20180409224736",
    "sign": "这个服务是否要求md5签名",
    "response": {//这个是centerorder 返回的状态结果
      "code": "1999",
      "message": "错误信息"
    }
  },
  "business":[{//这个是相应的业务系统返回的结果，（受理为空，查询时不为空）
    "response": {
      "code": "1999",
      "message": "错误消息"
    }
    //相应内容
  }]
}

六、系统调用方式

七、请求下游系统json协议模板
1、请求模板
{
  "orders": {
    "transactionId": "100000000020180409224736000001",
    "requestTime": "20180409224736",
"orderTypeCd":"订单类型,查询,受理",
"dataFlowId":"20020180000001",
    "businessType":"Q"
  },
  "business": [{
    "bId":"12345678",
    "serviceCode": "querycustinfo",
    "serviceName": "查询客户",
    "remark": "备注",
    "datas": [{
    //这里是具体业务
    }],
    "attrs": [{
    "specCd": "配置的字段id",
    "value": "具体值"
    }]
  }]
}

businessType Q 表示 请求报文 N通知报文

2、返回或通知模板
{
  "orders": {
    "transactionId": "100000000020180409224736000001",
    "responseTime": "20180409224736",
"orderTypeCd":"订单类型,查询,受理",
"dataFlowId":"20020180000001",
    "businessType":"N"
  },
  "business":[{//这个是相应的业务系统返回的结果，（受理为空，查询时不为空）
    "response": {
      "code": "1999",
      "message": "错误消息"
    },
    "bId":"12345678",
    "serviceCode": "querycustinfo"
    //其他字段
  }]
}
注意：code 为0000 表示成功
3、竣工模板
{
  "orders": {
    "transactionId": "100000000020180409224736000001",
    "requestTime": "20180409224736",
"orderTypeCd":"订单类型,查询,受理",
"dataFlowId":"20020180000001",
    "businessType":"N"
  },
  "business":[{//这个是相应的业务系统返回的结果，（受理为空，查询时不为空）
    "response": {
      "code": "1999",
      "message": "错误消息"
    },
    "bId":"12345678",
    "serviceCode": "querycustinfo"
    //其他字段
  }]
}
注意：code 为0000 表示成功


七、状态码说明
状态编码	描述
0000	成功
1999	未知失败
1998	系统内部错误
1997	调用下游系统超时

