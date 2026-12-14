# RabbitMQ 配置目录（已挂载进容器）
#
# rabbitmq.conf    -> /etc/rabbitmq/rabbitmq.conf
# enabled_plugins  -> /etc/rabbitmq/enabled_plugins
#
# 修改后执行: docker compose --profile rabbitmq up -d rabbitmq
# 不要把本目录整体挂到 /etc/rabbitmq，多余文件会盖掉镜像里的 conf.d。
