```
# container/create
> 2016/05/17 16:58:24.864417  length=1557 from=0 to=1556
POST /v1.23/containers/create HTTP/1.1\r
Host: 127.0.0.1:1234\r
User-Agent: Docker-Client/1.11.1 (linux)\r
Content-Length: 1374\r
Content-Type: application/json\r
Accept-Encoding: gzip\r
\r
{"Hostname":"","Domainname":"","User":"","AttachStdin":false,"AttachStdout":false,"AttachStderr":false,"Tty":false,"OpenStdin":false,"StdinOnce":false,"Env":[],"Cmd":null,"Image":"busybox:latest","Volumes":{},"WorkingDir":"","Entrypoint":null,"OnBuild":null,"Labels":{},"HostConfig":{"Binds":null,"ContainerIDFile":"","LogConfig":{"Type":"","Config":{}},"NetworkMode":"default","PortBindings":{},"RestartPolicy":{"Name":"no","MaximumRetryCount":0},"AutoRemove":false,"VolumeDriver":"","VolumesFrom":null,"CapAdd":null,"CapDrop":null,"Dns":[],"DnsOptions":[],"DnsSearch":[],"ExtraHosts":null,"GroupAdd":null,"IpcMode":"","Cgroup":"","Links":null,"OomScoreAdj":0,"PidMode":"","Privileged":false,"PublishAllPorts":false,"ReadonlyRootfs":false,"SecurityOpt":null,"StorageOpt":null,"UTSMode":"","UsernsMode":"","ShmSize":0,"ConsoleSize":[0,0],"Isolation":"","CpuShares":0,"Memory":0,"CgroupParent":"","BlkioWeight":0,"BlkioWeightDevice":null,"BlkioDeviceReadBps":null,"BlkioDeviceWriteBps":null,"BlkioDeviceReadIOps":null,"BlkioDeviceWriteIOps":null,"CpuPeriod":0,"CpuQuota":0,"CpusetCpus":"","CpusetMems":"","Devices":[],"DiskQuota":0,"KernelMemory":0,"MemoryReservation":0,"MemorySwap":0,"MemorySwappiness":-1,"OomKillDisable":false,"PidsLimit":0,"Ulimits":null,"CpuCount":0,"CpuPercent":0,"BlkioIOps":0,"BlkioBps":0,"SandboxSize":0},"NetworkingConfig":{"EndpointsConfig":{}}}

< 2016/05/17 16:58:24.890653  length=218 from=0 to=217
HTTP/1.1 404 Not Found\r
Content-Type: text/plain; charset=utf-8\r
Server: Docker/1.11.1 (linux)\r
X-Content-Type-Options: nosniff\r
Date: Tue, 17 May 2016 08:58:24 GMT\r
Content-Length: 30\r
\r
No such image: busybox:latest

# /info
> 2016/05/17 16:58:24.892452  length=115 from=1557 to=1671
GET /v1.23/info HTTP/1.1\r
Host: 127.0.0.1:1234\r
User-Agent: Docker-Client/1.11.1 (linux)\r
Accept-Encoding: gzip\r
\r
< 2016/05/17 16:58:24.896811  length=1520 from=218 to=1737
HTTP/1.1 200 OK\r
Content-Type: application/json\r
Server: Docker/1.11.1 (linux)\r
Date: Tue, 17 May 2016 08:58:24 GMT\r
Content-Length: 1379\r
\r
{"ID":"V4YL:7XV2:FEGQ:YQ4B:JHBA:SEO7:Y5F2:LOLT:4SJY:EVJ7:YTH7:HHYA","Containers":6,"ContainersRunning":3,"ContainersPaused":0,"ContainersStopped":3,"Images":7,"Driver":"btrfs","DriverStatus":[["Build Version","Btrfs v4.4"],["Library Version","101"]],"SystemStatus":null,"Plugins":{"Volume":["local"],"Network":["host","bridge","null"],"Authorization":null},"MemoryLimit":true,"SwapLimit":false,"KernelMemory":true,"CpuCfsPeriod":true,"CpuCfsQuota":true,"CPUShares":true,"CPUSet":true,"IPv4Forwarding":true,"BridgeNfIptables":true,"BridgeNfIp6tables":true,"Debug":false,"NFd":22,"OomKillDisable":true,"NGoroutines":52,"SystemTime":"2016-05-17T16:58:24.896502192+08:00","ExecutionDriver":"","LoggingDriver":"json-file","CgroupDriver":"cgroupfs","NEventsListener":1,"KernelVersion":"4.4.0-22-generic","OperatingSystem":"Ubuntu 16.04 LTS","OSType":"linux","Architecture":"x86_64","IndexServerAddress":"https://index.docker.io/v1/","RegistryConfig":{"InsecureRegistryCIDRs":["127.0.0.0/8"],"IndexConfigs":{"docker.io":{"Name":"docker.io","Mirrors":null,"Secure":true,"Official":true}},"Mirrors":null},"NCPU":4,"MemTotal":2097278976,"DockerRootDir":"/run/wisnuc/volumes/da2ba49b-1d16-4f6e-8005-bfaedd110814/graph","HttpProxy":"","HttpsProxy":"","NoProxy":"","Name":"xenialfinal","Labels":null,"ExperimentalBuild":false,"ServerVersion":"1.11.1","ClusterStore":"","ClusterAdvertise":""}

# /images/create
> 2016/05/17 16:58:24.902186  length=222 from=1672 to=1893
POST /v1.23/images/create?fromImage=busybox&tag=latest HTTP/1.1\r
Host: 127.0.0.1:1234\r
User-Agent: Docker-Client/1.11.1 (linux)\r
Content-Length: 0\r
Content-Type: text/plain\r
X-Registry-Auth: e30=\r
Accept-Encoding: gzip\r
\r
< 2016/05/17 16:58:32.557723  length=364 from=1738 to=2101
HTTP/1.1 200 OK\r
Content-Type: application/json\r
Server: Docker/1.11.1 (linux)\r
Date: Tue, 17 May 2016 08:58:32 GMT\r
Transfer-Encoding: chunked\r
\r
39\r
{"status":"Pulling from library/busybox","id":"latest"}\r
\r
47\r
{"status":"Pulling fs layer","progressDetail":{},"id":"385e281300cc"}\r
\r
47\r
{"status":"Pulling fs layer","progressDetail":{},"id":"a3ed95caeb02"}\r
\r
< 2016/05/17 16:58:36.359280  length=190 from=2102 to=2291
b8\r
{"status":"Downloading","progressDetail":{"current":16384,"total":675992},"progress":"[=\\u003e                                                 ] 16.38 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:36.795102  length=190 from=2292 to=2481
b8\r
{"status":"Downloading","progressDetail":{"current":32768,"total":675992},"progress":"[==\\u003e                                                ] 32.77 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:37.255352  length=190 from=2482 to=2671
b8\r
{"status":"Downloading","progressDetail":{"current":49152,"total":675992},"progress":"[===\\u003e                                               ] 49.15 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:37.764200  length=190 from=2672 to=2861
b8\r
{"status":"Downloading","progressDetail":{"current":64478,"total":675992},"progress":"[====\\u003e                                              ] 64.48 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:37.982145  length=181 from=2862 to=3042
af\r
{"status":"Downloading","progressDetail":{"current":32,"total":32},"progress":"[==================================================\\u003e]     32 B/32 B","id":"a3ed95caeb02"}\r
\r
< 2016/05/17 16:58:37.982509  length=157 from=3043 to=3199
49\r
{"status":"Verifying Checksum","progressDetail":{},"id":"a3ed95caeb02"}\r
\r
48\r
{"status":"Download complete","progressDetail":{},"id":"a3ed95caeb02"}\r
\r
< 2016/05/17 16:58:38.438525  length=190 from=3200 to=3389
b8\r
{"status":"Downloading","progressDetail":{"current":80862,"total":675992},"progress":"[=====\\u003e                                             ] 80.86 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:38.871787  length=190 from=3390 to=3579
b8\r
{"status":"Downloading","progressDetail":{"current":97246,"total":675992},"progress":"[=======\\u003e                                           ] 97.25 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:39.523004  length=191 from=3580 to=3770
b9\r
{"status":"Downloading","progressDetail":{"current":113630,"total":675992},"progress":"[========\\u003e                                          ] 113.6 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:39.987568  length=191 from=3771 to=3961
b9\r
{"status":"Downloading","progressDetail":{"current":130014,"total":675992},"progress":"[=========\\u003e                                         ]   130 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:40.439950  length=191 from=3962 to=4152
b9\r
{"status":"Downloading","progressDetail":{"current":146398,"total":675992},"progress":"[==========\\u003e                                        ] 146.4 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:40.897773  length=191 from=4153 to=4343
b9\r
{"status":"Downloading","progressDetail":{"current":162782,"total":675992},"progress":"[============\\u003e                                      ] 162.8 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:41.129793  length=191 from=4344 to=4534
b9\r
{"status":"Downloading","progressDetail":{"current":179166,"total":675992},"progress":"[=============\\u003e                                     ] 179.2 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:41.581598  length=191 from=4535 to=4725
b9\r
{"status":"Downloading","progressDetail":{"current":195550,"total":675992},"progress":"[==============\\u003e                                    ] 195.6 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:42.273390  length=191 from=4726 to=4916
b9\r
{"status":"Downloading","progressDetail":{"current":211934,"total":675992},"progress":"[===============\\u003e                                   ] 211.9 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:42.497876  length=191 from=4917 to=5107
b9\r
{"status":"Downloading","progressDetail":{"current":228318,"total":675992},"progress":"[================\\u003e                                  ] 228.3 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:42.941425  length=191 from=5108 to=5298
b9\r
{"status":"Downloading","progressDetail":{"current":244702,"total":675992},"progress":"[==================\\u003e                                ] 244.7 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:43.403654  length=191 from=5299 to=5489
b9\r
{"status":"Downloading","progressDetail":{"current":261086,"total":675992},"progress":"[===================\\u003e                               ] 261.1 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:44.082076  length=191 from=5490 to=5680
b9\r
{"status":"Downloading","progressDetail":{"current":277470,"total":675992},"progress":"[====================\\u003e                              ] 277.5 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:44.541122  length=191 from=5681 to=5871
b9\r
{"status":"Downloading","progressDetail":{"current":293854,"total":675992},"progress":"[=====================\\u003e                             ] 293.9 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:44.796610  length=191 from=5872 to=6062
b9\r
{"status":"Downloading","progressDetail":{"current":310238,"total":675992},"progress":"[======================\\u003e                            ] 310.2 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:45.480990  length=191 from=6063 to=6253
b9\r
{"status":"Downloading","progressDetail":{"current":326622,"total":675992},"progress":"[========================\\u003e                          ] 326.6 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:45.481683  length=191 from=6254 to=6444
b9\r
{"status":"Downloading","progressDetail":{"current":343006,"total":675992},"progress":"[=========================\\u003e                         ]   343 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:45.952372  length=191 from=6445 to=6635
b9\r
{"status":"Downloading","progressDetail":{"current":359390,"total":675992},"progress":"[==========================\\u003e                        ] 359.4 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:46.170245  length=191 from=6636 to=6826
b9\r
{"status":"Downloading","progressDetail":{"current":375774,"total":675992},"progress":"[===========================\\u003e                       ] 375.8 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:46.890488  length=191 from=6827 to=7017
b9\r
{"status":"Downloading","progressDetail":{"current":392158,"total":675992},"progress":"[=============================\\u003e                     ] 392.2 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:47.102855  length=191 from=7018 to=7208
b9\r
{"status":"Downloading","progressDetail":{"current":408542,"total":675992},"progress":"[==============================\\u003e                    ] 408.5 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:47.540195  length=191 from=7209 to=7399
b9\r
{"status":"Downloading","progressDetail":{"current":424926,"total":675992},"progress":"[===============================\\u003e                   ] 424.9 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:48.001045  length=191 from=7400 to=7590
b9\r
{"status":"Downloading","progressDetail":{"current":441310,"total":675992},"progress":"[================================\\u003e                  ] 441.3 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:48.452286  length=191 from=7591 to=7781
b9\r
{"status":"Downloading","progressDetail":{"current":457694,"total":675992},"progress":"[=================================\\u003e                 ] 457.7 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:48.678702  length=191 from=7782 to=7972
b9\r
{"status":"Downloading","progressDetail":{"current":474078,"total":675992},"progress":"[===================================\\u003e               ] 474.1 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:49.179643  length=191 from=7973 to=8163
b9\r
{"status":"Downloading","progressDetail":{"current":490462,"total":675992},"progress":"[====================================\\u003e              ] 490.5 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:49.411258  length=191 from=8164 to=8354
b9\r
{"status":"Downloading","progressDetail":{"current":506846,"total":675992},"progress":"[=====================================\\u003e             ] 506.8 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:49.879339  length=191 from=8355 to=8545
b9\r
{"status":"Downloading","progressDetail":{"current":523230,"total":675992},"progress":"[======================================\\u003e            ] 523.2 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:50.411091  length=191 from=8546 to=8736
b9\r
{"status":"Downloading","progressDetail":{"current":539614,"total":675992},"progress":"[=======================================\\u003e           ] 539.6 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:51.761729  length=191 from=8737 to=8927
b9\r
{"status":"Downloading","progressDetail":{"current":555998,"total":675992},"progress":"[=========================================\\u003e         ]   556 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:52.191225  length=191 from=8928 to=9118
b9\r
{"status":"Downloading","progressDetail":{"current":572382,"total":675992},"progress":"[==========================================\\u003e        ] 572.4 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:52.420736  length=191 from=9119 to=9309
b9\r
{"status":"Downloading","progressDetail":{"current":588766,"total":675992},"progress":"[===========================================\\u003e       ] 588.8 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:53.534302  length=191 from=9310 to=9500
b9\r
{"status":"Downloading","progressDetail":{"current":605150,"total":675992},"progress":"[============================================\\u003e      ] 605.1 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:53.535813  length=191 from=9501 to=9691
b9\r
{"status":"Downloading","progressDetail":{"current":621534,"total":675992},"progress":"[=============================================\\u003e     ] 621.5 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.435513  length=191 from=9692 to=9882
b9\r
{"status":"Downloading","progressDetail":{"current":637918,"total":675992},"progress":"[===============================================\\u003e   ] 637.9 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.437337  length=191 from=9883 to=10073
b9\r
{"status":"Downloading","progressDetail":{"current":654302,"total":675992},"progress":"[================================================\\u003e  ] 654.3 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.893736  length=191 from=10074 to=10264
b9\r
{"status":"Downloading","progressDetail":{"current":670686,"total":675992},"progress":"[=================================================\\u003e ] 670.7 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.894534  length=79 from=10265 to=10343
49\r
{"status":"Verifying Checksum","progressDetail":{},"id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.894661  length=78 from=10344 to=10421
48\r
{"status":"Download complete","progressDetail":{},"id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.898730  length=189 from=10422 to=10610
b7\r
{"status":"Extracting","progressDetail":{"current":32768,"total":675992},"progress":"[==\\u003e                                                ] 32.77 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.914549  length=189 from=10611 to=10799
b7\r
{"status":"Extracting","progressDetail":{"current":65536,"total":675992},"progress":"[====\\u003e                                              ] 65.54 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.916924  length=189 from=10800 to=10988
b7\r
{"status":"Extracting","progressDetail":{"current":98304,"total":675992},"progress":"[=======\\u003e                                           ]  98.3 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.926583  length=190 from=10989 to=11178
b8\r
{"status":"Extracting","progressDetail":{"current":131072,"total":675992},"progress":"[=========\\u003e                                         ] 131.1 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.930015  length=190 from=11179 to=11368
b8\r
{"status":"Extracting","progressDetail":{"current":163840,"total":675992},"progress":"[============\\u003e                                      ] 163.8 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.931787  length=190 from=11369 to=11558
b8\r
{"status":"Extracting","progressDetail":{"current":196608,"total":675992},"progress":"[==============\\u003e                                    ] 196.6 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.934984  length=190 from=11559 to=11748
b8\r
{"status":"Extracting","progressDetail":{"current":229376,"total":675992},"progress":"[================\\u003e                                  ] 229.4 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.936383  length=190 from=11749 to=11938
b8\r
{"status":"Extracting","progressDetail":{"current":262144,"total":675992},"progress":"[===================\\u003e                               ] 262.1 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.940386  length=190 from=11939 to=12128
b8\r
{"status":"Extracting","progressDetail":{"current":294912,"total":675992},"progress":"[=====================\\u003e                             ] 294.9 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.940632  length=190 from=12129 to=12318
b8\r
{"status":"Extracting","progressDetail":{"current":327680,"total":675992},"progress":"[========================\\u003e                          ] 327.7 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.942934  length=190 from=12319 to=12508
b8\r
{"status":"Extracting","progressDetail":{"current":360448,"total":675992},"progress":"[==========================\\u003e                        ] 360.4 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.944248  length=190 from=12509 to=12698
b8\r
{"status":"Extracting","progressDetail":{"current":393216,"total":675992},"progress":"[=============================\\u003e                     ] 393.2 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.946263  length=190 from=12699 to=12888
b8\r
{"status":"Extracting","progressDetail":{"current":425984,"total":675992},"progress":"[===============================\\u003e                   ]   426 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.948484  length=190 from=12889 to=13078
b8\r
{"status":"Extracting","progressDetail":{"current":458752,"total":675992},"progress":"[=================================\\u003e                 ] 458.8 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.950212  length=190 from=13079 to=13268
b8\r
{"status":"Extracting","progressDetail":{"current":491520,"total":675992},"progress":"[====================================\\u003e              ] 491.5 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.952799  length=190 from=13269 to=13458
b8\r
{"status":"Extracting","progressDetail":{"current":524288,"total":675992},"progress":"[======================================\\u003e            ] 524.3 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.954670  length=190 from=13459 to=13648
b8\r
{"status":"Extracting","progressDetail":{"current":557056,"total":675992},"progress":"[=========================================\\u003e         ] 557.1 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.957226  length=190 from=13649 to=13838
b8\r
{"status":"Extracting","progressDetail":{"current":589824,"total":675992},"progress":"[===========================================\\u003e       ] 589.8 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.959463  length=190 from=13839 to=14028
b8\r
{"status":"Extracting","progressDetail":{"current":622592,"total":675992},"progress":"[==============================================\\u003e    ] 622.6 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.961452  length=190 from=14029 to=14218
b8\r
{"status":"Extracting","progressDetail":{"current":655360,"total":675992},"progress":"[================================================\\u003e  ] 655.4 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.968162  length=190 from=14219 to=14408
b8\r
{"status":"Extracting","progressDetail":{"current":675992,"total":675992},"progress":"[==================================================\\u003e]   676 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.979938  length=190 from=14409 to=14598
b8\r
{"status":"Extracting","progressDetail":{"current":675992,"total":675992},"progress":"[==================================================\\u003e]   676 kB/676 kB","id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.986135  length=74 from=14599 to=14672
44\r
{"status":"Pull complete","progressDetail":{},"id":"385e281300cc"}\r
\r
< 2016/05/17 16:58:54.988769  length=180 from=14673 to=14852
ae\r
{"status":"Extracting","progressDetail":{"current":32,"total":32},"progress":"[==================================================\\u003e]     32 B/32 B","id":"a3ed95caeb02"}\r
\r
< 2016/05/17 16:58:55.005054  length=180 from=14853 to=15032
ae\r
{"status":"Extracting","progressDetail":{"current":32,"total":32},"progress":"[==================================================\\u003e]     32 B/32 B","id":"a3ed95caeb02"}\r
\r
< 2016/05/17 16:58:55.017437  length=74 from=15033 to=15106
44\r
{"status":"Pull complete","progressDetail":{},"id":"a3ed95caeb02"}\r
\r
< 2016/05/17 16:58:55.019127  length=175 from=15107 to=15281
5e\r
{"status":"Digest: sha256:4a887a2326ec9e0fa90cce7b4764b0e627b5d6afcb81a3f73c85dc29cea00048"}\r
\r
40\r
{"status":"Status: Downloaded newer image for busybox:latest"}\r
\r
0\r
\r

# /containers/create
> 2016/05/17 16:58:55.019527  length=1557 from=1894 to=3450
POST /v1.23/containers/create HTTP/1.1\r
Host: 127.0.0.1:1234\r
User-Agent: Docker-Client/1.11.1 (linux)\r
Content-Length: 1374\r
Content-Type: application/json\r
Accept-Encoding: gzip\r
\r
{"Hostname":"","Domainname":"","User":"","AttachStdin":false,"AttachStdout":false,"AttachStderr":false,"Tty":false,"OpenStdin":false,"StdinOnce":false,"Env":[],"Cmd":null,"Image":"busybox:latest","Volumes":{},"WorkingDir":"","Entrypoint":null,"OnBuild":null,"Labels":{},"HostConfig":{"Binds":null,"ContainerIDFile":"","LogConfig":{"Type":"","Config":{}},"NetworkMode":"default","PortBindings":{},"RestartPolicy":{"Name":"no","MaximumRetryCount":0},"AutoRemove":false,"VolumeDriver":"","VolumesFrom":null,"CapAdd":null,"CapDrop":null,"Dns":[],"DnsOptions":[],"DnsSearch":[],"ExtraHosts":null,"GroupAdd":null,"IpcMode":"","Cgroup":"","Links":null,"OomScoreAdj":0,"PidMode":"","Privileged":false,"PublishAllPorts":false,"ReadonlyRootfs":false,"SecurityOpt":null,"StorageOpt":null,"UTSMode":"","UsernsMode":"","ShmSize":0,"ConsoleSize":[0,0],"Isolation":"","CpuShares":0,"Memory":0,"CgroupParent":"","BlkioWeight":0,"BlkioWeightDevice":null,"BlkioDeviceReadBps":null,"BlkioDeviceWriteBps":null,"BlkioDeviceReadIOps":null,"BlkioDeviceWriteIOps":null,"CpuPeriod":0,"CpuQuota":0,"CpusetCpus":"","CpusetMems":"","Devices":[],"DiskQuota":0,"KernelMemory":0,"MemoryReservation":0,"MemorySwap":0,"MemorySwappiness":-1,"OomKillDisable":false,"PidsLimit":0,"Ulimits":null,"CpuCount":0,"CpuPercent":0,"BlkioIOps":0,"BlkioBps":0,"SandboxSize":0},"NetworkingConfig":{"EndpointsConfig":{}}}
< 2016/05/17 16:58:55.044513  length=234 from=15282 to=15515
HTTP/1.1 201 Created\r
Content-Type: application/json\r
Server: Docker/1.11.1 (linux)\r
Date: Tue, 17 May 2016 08:58:55 GMT\r
Content-Length: 90\r
\r
{"Id":"8790baa91502aa4ee46079886ed5c74d116c08cc009c815f2f2b7f130cf0c72b","Warnings":null}

# containers/start
> 2016/05/17 16:58:55.049089  length=238 from=3451 to=3688
POST /v1.23/containers/8790baa91502aa4ee46079886ed5c74d116c08cc009c815f2f2b7f130cf0c72b/start HTTP/1.1\r
Host: 127.0.0.1:1234\r
User-Agent: Docker-Client/1.11.1 (linux)\r
Content-Length: 0\r
Content-Type: text/plain\r
Accept-Encoding: gzip\r
\r
< 2016/05/17 16:58:55.230332  length=95 from=15516 to=15610
HTTP/1.1 204 No Content\r
Server: Docker/1.11.1 (linux)\r
Date: Tue, 17 May 2016 08:58:55 GMT\r
\r
```