open-hackathon共两个config_sample.py文件，分别用来配置open-hackathon-server和open-hackathon-client。使用时应先将相应的config_sample.py在其目录下复制并改名为config.py。
## server端配置config.py
1. `MONGODB_HOST, MONGODB_PORT, MONGODB_DB` 用于配置mongodb服务器运行时的参数；
2. `HACKATHON_SERVER_ENDPOINT`：配置open-hackathon-server运行在哪一台服务器上，本地运行可以写HACKATHON_SERVER_ENDPOINT = "localhost:15000"；

## client端配置config.py