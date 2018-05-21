# 撤单过程

## 请求报文：

{

  "orders": {

    "transactionId": "100000000020180409224736000001",

    "requestTime": "20180409224736",

    "orderTypeCd":"订单类型,查询,受理",

    "dataFlowId":"20020180000001",

    "businessType":"DO"

  },

  "business": {

    "bId":"12345678",

    "serviceCode": "save.user.userInfo"

  }

}

## 返回报文

异步时，不需要 返回报文，同步时，

{//这个是相应的业务系统返回的结果，（受理为空，查询时不为空）

  "transactionId": "100000000020180409224736000001",

  "responseTime": "20180409224736",

  "businessType":"DO",

  "bId":"12345678",

  "orderTypeCd":"",

  "dataFlowId":"",

  "serviceCode":"",

  "response": {

    "code": "1999",

    "message": "具体值"

  }

  //相应内容

}