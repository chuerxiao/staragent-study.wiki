Welcome to the staragent-study wiki!
#  Install
http://cise-rdc-staragent.oss-cn-zhangjiakou.aliyuncs.com/staragent/install.sh?spm=5176.doc54836.2.4.UdNF9v&file=install.sh
# Package
http://agent-install-default.oss-cn-hangzhou.aliyuncs.com/production-agent.tgz
#  API
https://help.aliyun.com/document_detail/62360.html?spm=5176.10695662.1996646101.searchclickresult.7394b221LLs7cc
##  curl http://staragent-configservice.aliyuncs.com/api/configservice
```json
{"timestamp":1517107548917,"status":400,"error":"Bad Request","exception":"org.springframework.web.bind.UnsatisfiedServletRequestParameterException","message":"Parameter conditions \"action=findChannelListForChannel\" OR \"action=registrationChannel\" OR \"action=findChannelListForAgent\" OR \"action=findAllChannelClient\" not met for actual request parameters: ","path":"/api/configservice"}
```

##  curl http://staragent-configservice.aliyuncs.com/api/configservice?action=findAllChannelClient
```json
{"appCode":"_successful_","msg":"","restCode":200,"result":[{"gmtCreate":1503596194000,"gmtModified":1517107715000,"id":1,"ip":"11.193.99.12","lastHeartbeatTime":1517107715000,"port":8001,"role":"proxy","status":"NORMAL"},{"gmtCreate":1503596202000,"gmtModified":1517107719000,"id":3,"ip":"11.193.99.39","lastHeartbeatTime":1517107719000,"port":8001,"role":"proxy","status":"NORMAL"},{"gmtCreate":1503596202000,"gmtModified":1517107720000,"id":4,"ip":"11.193.99.29","lastHeartbeatTime":1517107721000,"port":8001,"role":"proxy","status":"NORMAL"},{"gmtCreate":1503596203000,"gmtModified":1517107713000,"id":5,"ip":"11.193.99.38","lastHeartbeatTime":1517107714000,"port":8001,"role":"proxy","status":"NORMAL"},{"gmtCreate":1503596209000,"gmtModified":1517107733000,"id":6,"ip":"11.193.101.38","lastHeartbeatTime":1517107734000,"port":8001,"role":"proxy","status":"NORMAL"},{"gmtCreate":1510755152000,"gmtModified":1517107714000,"id":72,"ip":"11.193.99.17","lastHeartbeatTime":1517107714000,"port":8001,"role":"proxy","status":"NORMAL"},{"gmtCreate":1510755326000,"gmtModified":1517107707000,"id":73,"ip":"11.193.99.34","lastHeartbeatTime":1517107708000,"port":8001,"role":"proxy","status":"NORMAL"},{"gmtCreate":1512049794000,"gmtModified":1517107706000,"id":75,"ip":"10.152.28.116","lastHeartbeatTime":1517107707000,"port":8001,"role":"proxy","status":"NORMAL"},{"gmtCreate":1512050122000,"gmtModified":1517107724000,"id":76,"ip":"11.193.109.57","lastHeartbeatTime":1517107724000,"port":8001,"role":"proxy","status":"NORMAL"},{"gmtCreate":1513648966000,"gmtModified":1517107751000,"id":86,"ip":"11.193.49.131","lastHeartbeatTime":1517107751000,"port":8001,"role":"proxy","status":"NORMAL"}]}
```
##   curl 'http://staragent-configservice.aliyuncs.com/api/configservice?action=findChannelListForAgent&agentIpList=101.37.119.155%2C10.80.237.52&needAllChannels=true&serviceTag=ea263ff8-2d60-48f0-86c4-33a04214cad9&version=2'
```json
{"appCode":"_successful_","msg":"","restCode":200,"result":{"allChannels":[],"channelIPPort":[{"ip":"100.100.21.62","port":8000},{"ip":"11.193.99.17","port":8000},{"ip":"100.100.18.88","port":8000},{"ip":"182.92.29.36","port":8000},{"ip":"100.100.27.188","port":8000},{"ip":"100.100.18.89","port":8000},{"ip":"182.92.29.39","port":8000},{"ip":"100.100.21.61","port":8000},{"ip":"100.100.27.189","port":8000},{"ip":"100.100.45.100","port":8000},{"ip":"100.100.45.99","port":8000},{"ip":"11.193.99.34","port":8000}],"downloadServerHostPort":[]}}
```
