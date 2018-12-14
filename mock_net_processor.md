mock_net_processor 将MockNet注解的接口 映射到指定的mock接口地址（YApi等mock平台），方便开发对各种数据状态自测调试。

使用方法

1. 直接手动指定要mock的接口
添加OkHttp拦截器，指定原始的Host，mock的地址已经要mock的接口列表

`
.addInterceptor(new NetMockedInterceptor(BuildConfig.HOST,BuildConfig.URL_MOCK,new String[]{"你要mock拦截的接口列表"}))
`

2. 使用MockNet注解（推荐）

* 项目添加依赖

`debugAnnotationProcessor project(':mock_net_processor')`

* 对接口使用MockNet注解

`  @MockNet @POST("managerApi/managerLogin") Maybe<LoginResult.SaleInfo> managerLogin(
      @Body PagerReqMix<HashMap<String, String>> loginInfo);`

* 添加拦截器

`.addInterceptor(new NetMockedInterceptor(BuildConfig.HOST,BuildConfig.URL_MOCK))`
