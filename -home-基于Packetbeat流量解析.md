# 1. 旁路流量
旁路流量是基于网络设备，在目标流量同层或上层网络中并联接入网路，依赖交换设备将目标流量镜像至观察端，如图所示：

![image](https://user-images.githubusercontent.com/12180854/180422743-f2866d71-3585-4dea-944f-c077f1f77bcb.png)

* [交换机设备流量镜像配置(华为S5720 EI)](https://support.huawei.com/hedex/hdx.do?lib=EDOC1000177836AZG11278&docid=EDOC1000177836&lang=zh&v=15&tocLib=EDOC1000177836AZG11278&tocV=15&id=dc_cfg_mirror_1001&tocURL=resources%2525252Fdc%2525252Fdc_cfg_mirror_1001.html&p=t&fe=1&ui=3&keyword=%2525252525u955c%2525252525u50cf)
```
<HUAWEI> system-view
[HUAWEI] observe-port 1 interface gigabitethernet 0/0/2
[HUAWEI] interface gigabitethernet 0/0/1 
[HUAWEI-GigabitEthernet0/0/1] port-mirroring to observe-port 1 inbound
[HUAWEI-GigabitEthernet0/0/1] quit
[HUAWEI] quit
<Switch> display observe-port
----------------------------------------------------------------------
Index          : 1   
Untag-packet   : No   
Interface      : GigabitEthernet0/0/2   
----------------------------------------------------------------------


<Switch> display port-mirroring   
----------------------------------------------------------------------   
Observe-port 1 : GigabitEthernet0/0/2   
----------------------------------------------------------------------   
Port-mirror:   
----------------------------------------------------------------------        
Mirror-port               Direction  Observe-port   
----------------------------------------------------------------------   
1    GigabitEthernet0/0/1      Inbound    Observe-port 1   
----------------------------------------------------------------------
```

# 2. Packetbeat流量抓取
* 安装Packetbeat
```
curl -L -O https://artifacts.elastic.co/downloads/beats/packetbeat/packetbeat-8.2.0-linux-x86_64.tar.gz 
tar xzvf packetbeat-8.2.0-linux-x86_64.tar.gz
```
* 抓取HTTP关键配置
```
packetbeat.interfaces.device: enp0s31f6
packetbeat.interfaces.type: af_packet
packetbeat.interfaces.buffer_size_mb: 500
packetbeat.interfaces.auto_promisc_mode: true

packetbeat.protocols:
- type: http
  # Configure the ports where to listen for HTTP traffic. You can disable
  # the HTTP protocol by commenting out the list of ports.
  ports: [80]
  send_request: true
  send_response: true
  include_body_for: ["text/html","application/json"]
  send_all_headers: true
- type: tls
  send_certificates: true
  include_raw_certificates: false
  include_detailed_fields: true
  fingerprints: [ md5, sha1, sha256 ]
  # Configure the ports where to listen for TLS traffic. You can disable
  # the TLS protocol by commenting out the list of ports.
  ports:
    - 443   # HTTPS
    - 993   # IMAPS
    - 995   # POP3S
    - 5223  # XMPP over SSL
    - 8443
    - 8883  # Secure MQTT
    - 9243  # Elasticsearch
  send_request: true
  send_response: true
  send_all_headers: true

```

* 运行packetbeat
```
{Packetbeat_HOME}/packetbeat -e
```

* 附Elasticsearch 接收数据源配置
```
vi {Packetbeat_HOME}/packetbeat.yml

output.elasticsearch:
  # Array of hosts to connect to.
  hosts: ["https://IP:9200"]

  # Protocol - either `http` (default) or `https`.
  # protocol: "https"

  # Authentication credentials - either API key or username/password.
  #api_key: "id:api_key"
  username: "************"  # 必须有创建索引权限用户
  password: "************"
  ssl:
    enabled: true
    ca_trusted_fingerprint: "******************************"

```
