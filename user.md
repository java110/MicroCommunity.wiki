### 变更历史
版本|变更内容|变更时间|变更人员
:-: | :-: | :-: | :-:
v0.01|初稿|2018-07-24|wuxw

### 用户协议

orders节点 和 business节点在中心服务（center）中已经介绍，这里不再介绍，查看请点[orders和business介绍](center)，这里我们介绍datas节点下内容

父元素名称|参数名称|约束|类型|长度|描述|取值说明
 :-: | :-: | :-: | :-: | :-: | :-: | :-:
 datas|businessUser|1|Object|-|用户节点信息|-
 businessUser|userId|1|String|30|用户ID|新增时，写-1，其他时写存在userId
 businessUser|name|1|String|50|用户名称|-
 businessUser|email|?|String|30|邮箱|请填写XX@YY.ZZ格式的邮箱地址
 businessUser|address|?|String|200|现居住地址|XX市XX区XX路
 businessUser|password|?|String|128|加密后的用户密码|请用MD5加密
 businessUser|locationCd|?|String|8|用户地区|详见u_location
 businessUser|age|?|int|-|用户年龄|-
 businessUser|sex|?|String|1|用户性别|0表示男孩，1表示女孩
 businessUser|tel|?|String|11|用户手机号|-
 businessUser|level_cd|1|String|2|用户级别|关联user_level
 businessUser|businessUserAttr|?|Array|-|用户属性|-
 businessUserAttr|attrId|1|String|30|属性ID|新增时，写-1，其他时写存在attrId
 businessUserAttr|specCd|1|String|12|规格编码|由用户服务提供
 businessUserAttr|value|1|String|50|属性值|

请求报文格式：
```
{
  "orders": {
    "appId": "外系统ID，分配得到",
    "transactionId": "100000000020180409224736000001",
    "userId": "用户ID",
    "orderTypeCd": "订单类型,查询,受理",
    "requestTime": "20180409224736",
    "remark": "备注",
    "sign": "这个服务是否要求MD5签名",
    "attrs": [{
      "specCd": "配置的字段ID",
      "value": "具体值"
    }]
  },
  "business": [{
    "serviceCode": "save.user.info",
    "serviceName": "保存用户信息",
    "remark": "备注",
    "datas": {
      "businessUser": {
        "userId": "-1",
        "name": "张三",
        "email": "928255095@qq.com",
        "address": "青海省西宁市城中区129号",
        "password": "ERCBHDUYFJDNDHDJDNDJDHDUDHDJDDKDK",
        "locationCd": "001",
        "age": 19,
        "sex": "0",
        "tel": "17797173943",
        "level_cd": "1",
        "businessUserAttr": [{
          "attrId":"-1",
          "specCd":"1001",
          "value":"01"
        }]
      }
    },
    "attrs": [{
      "specCd": "配置的字段ID",
      "value": "具体值"
    }]
  }]
}
```
