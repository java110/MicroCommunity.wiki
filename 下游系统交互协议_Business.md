# Business 过程

## 请求报文：

{

  "orders": {

    "transactionId": "100000000020180409224736000001",

    "requestTime": "20180409224736",

    "orderTypeCd":"订单类型,查询,受理",

    "dataFlowId":"20020180000001",

    "businessType":"B"

  },

  "business": {

    "bId":"12345678",

    "serviceCode": "save.user.userInfo",

    "serviceName": "用户信息保存",

    "remark": "备注",

    "datas": {

    }

  }

}


## 返回报文：

{//这个是相应的业务系统返回的结果，（受理为空，查询时不为空）

  "transactionId": "100000000020180409224736000001",

  "responseTime": "20180409224736",

  "businessType":"B",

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