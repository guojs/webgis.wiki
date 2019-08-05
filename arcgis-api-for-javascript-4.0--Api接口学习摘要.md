* Accessor:     抽象接口类，提供了属性获取、设置的方法； 
* collections:  集合，提供一系列类似数组的操作方法及监控集合变化的事件；
* workers:     对于webworkers的封装，充分利用多核CPU的计算能力；
* geometryEngine: 客户端地理空间分析引擎----空间实体相交、缓冲、裁剪、包含、
* geometryEngineAsync： 客户端空间分析异步引擎
* geodesicUtils:        大地测量、地理计算相关的，面积、距离、长度等。
* GeographicTransformation:  坐标转换

************************Layers***********************************
*  BaseDynamicLayer     服务端动态渲染的图层，每一次请求服务端重新生成图片
*  BaseElevationLayer   高层图层
*  BuildingSceneLayer   显示建筑物及其内部细节信息，通常展示BIM模型
*  CSVLayer             点数据图层（.csv or .txt）文件  经度（x），纬度(Y) 
*                       https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/2.5_week.csv
*  GeoJSONLayer         https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_month.geojson
*  GeoRSSLayer
*  GraphicsLayer       客户端图层 （点、线、面）
*  GroupLayer
   ImageryLayer













     