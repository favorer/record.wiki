[持续集成](http://techblog.netflix.com/2013/08/deploying-netflix-api.html)
[Canary](http://techblog.netflix.com/search?q=Canary)
http://techblog.netflix.com/2013/08/deploying-netflix-api.html
运维工具：
Fenzo：mesos调度器 http://dockone.io/article/636
Scryer：自动伸缩预测引擎 http://techblog.netflix.com/2013/11/scryer-netflixs-predictive-auto-scaling.html
Mantis：监控告警平台（和其他部件有机结合） http://techblog.netflix.com/2016/03/stream-processing-with-mantis.html

部署工具
Asgard/Spinnaker：http://techblog.netflix.com/2013/08/deploying-netflix-api.html

优化：
Reduce Chattiness：合并请求，客户端逻辑推至服务端并行化 http://techblog.netflix.com/2013/01/optimizing-netflix-api.html http://techblog.netflix.com/2012/07/embracing-differences-inside-netflix.html
benchmark tools:
NDBench：a pluggable cloud-enabled benchmarking tool that can be used across any data store system. NDBench aids in simulating the performance benchmark by mimicking several production use cases.
 http://techblog.netflix.com/2016/09/netflix-data-benchmark-benchmarking.html

预测：大数据+机器学习                                        --Fenzo、 Scryer
智能评估：高精准算法处理异常数据，准确评估   -- mantis
自动调整：灵活路由+智能自动化                          -- Zuul
保障体验：系统+设备级保障                                 -- mantis、Servo、Vector、Edda
ICE – 资源监控与展示
追踪缺陷：异常检测
Atlas –时间序列遥测平台
Winston – 故障跟踪处理
------------------
配置管理：Archaius
http://www.36dsj.com/archives/46549
http://techblog.netflix.com/2014/06/optimizing-netflix-streaming-experience.html
