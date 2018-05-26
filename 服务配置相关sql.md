SELECT * FROM c_app a WHERE a.`app_id` = '8000418001'; -- 外部应用配置表

SELECT * FROM c_route a WHERE a.`app_id` = '8000418001'; -- 路由表 ，及外部应用可以调用那些服务

SELECT * FROM c_service a WHERE a.`service_id` = '2' ; -- 服务表，及系统提供的开放服务能力

SELECT * FROM c_service_sql a WHERE a.`service_code` = 'query.console.menu'; -- 通用服务实现配置表，主要用于查询类服务配置