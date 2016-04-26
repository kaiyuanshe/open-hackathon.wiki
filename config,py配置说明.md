open-hackathon共两个config_sample.py文件，分别用来配置open-hackathon-server和open-hackathon-client。使用时应先将相应的config_sample.py在其目录下复制并改名为config.py。
## server端配置config.py
1. `MONGODB_HOST, MONGODB_PORT, MONGODB_DB` 用于配置mongodb服务器运行时的参数；
2. `HACKATHON_SERVER_ENDPOINT`：配置open-hackathon-server运行在哪一台服务器上，本地运行可以配置为`HACKATHON_SERVER_ENDPOINT = "localhost:15000"`；
3. `environment`: 配置运行使用的云资源，`local`表示使用本地，其它值表示使用azure资源；
4. `endpoint` 值为`HACKATHON_SERVER_ENDPOINT`，如需修改，可以修改`HACKATHON_SERVER_ENDPOINT`；
5. `app`下的`secret_key`：密码，用于加密secure session；
6. `mongodb`：mongodb的配置信息，如需修改，请修改`MONGODB_HOST, MONGODB_PORT, MONGODB_DB`；
7. `login`
   1. dd 
   2. ff
## client端配置config.py