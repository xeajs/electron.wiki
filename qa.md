```
问：如何自定义`webpack`？
答：path/root/scripts/ecs/webpack/Main|Render/*.js；

```

```
问：如何开启eslint实时校验？
答：path/root/config.js 可以配置eslint，tslint，nodemon是否启用；

```

```
问：如何修改项目端口？
答：path/root/config.js `port` 字段；

```

```
问：如何添加模块导入别名？
答：
    1、path/root/config.js `alias` 字段；
    2、path/root/tsconfig.json `paths` 字段

```

```
问：如何自定义 antd 主题？
答：path/root/src/Render/assets/css/antd/index.less;

```

```
问：axios发起的http请求如何终止|中断？
答：path/root/src/Render/axios/index.ts 下 有个辅助函数 InjectAbort。用辅助函数包裹一下axios的`AxiosRequestConfig`,则当前请求函数会被注入一个静态方法`abort`;参考 path/root/src/Render/service/Demo.ts；

```
