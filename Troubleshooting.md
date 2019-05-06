#### Error: Access is denied: C:\ProgramData\iotedgehubdev\data\certs\edge-device-ca 
Please try to remove folder "C:\ProgramData\iotedgehubdev\data" and then run setup command again


#### docker: Error response from daemon: Get https://registry-1.docker.io/v2/: net/http: request canceled while waiting for connection
This issue maybe related to the DNS or proxy settings, you can changing DNS to 8.8.8.8, and then changing it back to automatic. Related issue can be found here: https://github.com/docker/for-win/issues/1534

