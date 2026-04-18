## console 篇 - console.log 的 "bug" ?

一般来说，我们会使用 `console.log()` 来打印某个对象，并且，两次打印之间，还会对这个对象进行修改，最后我们查看打印的结果发现，修改前的打印和修改后的打印，竟然是一样的？这样出乎意料的情况，让我们难以继续 `console.log` 的调试。

口说无凭，举个例子把：

![](https://p1-jj.byteimg.com/tos-cn-i-t2oaga2asx/gold-user-assets/2018/12/11/1679a0d3a708ef3e~tplv-t2oaga2asx-jj-mark:3024:0:0:0:q75.awebp)

我们可以看到，一共有两次打印，一次是打印原始信息，一次是打印我们修改后的信息，并且我们把属性 `a` 从 `0` 改成 `1` ，`name` 属性从 `Tomek` 改成 `Not Tomek`

但打印的时候，两次都是我们修改之后的值？

那，为什么会出现这一现象？

说明：

> `console` 中打印出的对象，在你打印出他内容之前，是以引用的方式保存的。

知道了原因，对应的就知道该怎么处理这样的情况了：

-   打印一个从这个对象复制出来的对象。
-   使用资源面中的断点来调试
-   使用 `JSON.stringify()` 方法处理打印的结果
-   更多你可以想到的好方法~

留言

评论 50

![avatar](https://p26-passport.byteacctimg.com/img/user-avatar/20627a9f0463708e742d53bdd193bf16~100x100.awebp)

[

![adense的头像](https://p9-passport.byteacctimg.com/img/mosaic-legacy/3795/3047680722~100x100.awebp)

](https://juejin.cn/user/4336943686753918)

[

![啊欢啊的头像](https://p3-passport.byteacctimg.com/img/user-avatar/8aeaa2e6f5fe60b892351b78b57f0a3a~100x100.awebp)

](https://juejin.cn/user/897656401432312)

[

![一路向北wow的头像](https://p26-passport.byteacctimg.com/img/user-avatar/de52e55d747abcc53d5532d588509ccb~100x100.awebp)

](https://juejin.cn/user/3400105472033639)

刚参加工作的时候就被这个浪费了很多时间![[捂脸]](https://lf3-cdn-tos.bytescm.com/obj/static/xitu_juejin_web/img/jj_emoji_28.8981538.png)

[

![用户3382788610562的头像](https://p9-passport.byteacctimg.com/img/mosaic-legacy/3795/3033762272~100x100.awebp)

](https://juejin.cn/user/1517791688272221)

[

![查查茶叉的头像](https://p6-passport.byteacctimg.com/img/user-avatar/4b4780893d222d7e4afde5837c35fe2f~100x100.awebp)

](https://juejin.cn/user/2085101550187517)

在项目里面跑都会有这个，引用对象改动到一起了，合理

[

![汪洋sea的头像](https://p9-passport.byteacctimg.com/img/user-avatar/7a411212ab6fe1634216b42bc2b84e01~100x100.awebp)

](https://juejin.cn/user/694547078723358)

[

![一溪风月的头像](https://p26-passport.byteacctimg.com/img/user-avatar/475982530f0702230f9a261e570fa826~100x100.awebp)

](https://juejin.cn/user/9269909127831)

![[奸笑]](https://lf3-cdn-tos.bytescm.com/obj/static/xitu_juejin_web/img/jj_emoji_17.bcebf79.png)

[

![无他唯手熟尔的头像](https://p26-passport.byteacctimg.com/img/user-avatar/3e7e6c525e2b188a32b0cd744ba088ac~100x100.awebp)

](https://juejin.cn/user/506253038588103)

![[亲亲]](https://lf3-cdn-tos.bytescm.com/obj/static/xitu_juejin_web/img/jj_emoji_50.419e678.png)

[

![Tusi的头像](https://p6-passport.byteacctimg.com/img/user-avatar/b33b74844e65607c8b389af83d89aa10~100x100.awebp)

![VIP.4 融会贯通](https://lf3-cdn-tos.bytescm.com/obj/static/xitu_juejin_web/07302452a7ad81cb43a173b5cd580237.svg "VIP.4 融会贯通")



](https://juejin.cn/user/2752832847753085)

[

![ly_fashion的头像](https://p3-passport.byteacctimg.com/img/user-avatar/c5a1b4feabcc348fe7cdfc737fb45822~100x100.awebp)

](https://juejin.cn/user/2362175827225912)

[

![乘风之歌的头像](https://p3-passport.byteacctimg.com/img/user-avatar/3f5c21082aa3048c14660fdb3d3e3dee~100x100.awebp)

](https://juejin.cn/user/3966693683758680)

其实应该就是引用类型的锅吧，之前一般就是用 stringify() 处理的

[

![WSharkCoder的头像](https://p9-passport.byteacctimg.com/img/user-avatar/dcf92869b68e37b95064da507190acfb~100x100.awebp)

](https://juejin.cn/user/4239372503489422)

后端打工人2022年发现，好像没有这个问题了~！![[思考]](https://lf3-cdn-tos.bytescm.com/obj/static/xitu_juejin_web/img/jj_emoji_15.f58c082.png)

[

![乘风之歌的头像](https://p3-passport.byteacctimg.com/img/user-avatar/3f5c21082aa3048c14660fdb3d3e3dee~100x100.awebp)

](https://juejin.cn/user/3966693683758680)

[

![御三五的头像](https://p9-passport.byteacctimg.com/img/user-avatar/e4fbf3b532d171e6b95c5d1e53462e8c~100x100.awebp)

![VIP.5 如鱼得水](https://lf3-cdn-tos.bytescm.com/obj/static/xitu_juejin_web/162b40efbd71af9a806dd2b54c4580ef.svg "VIP.5 如鱼得水")



](https://juejin.cn/user/1750078240856174)

一次性执行上述代码好像确实没有了，但是分步执行，还有有的

查看全部 4 条回复

[

![调皮老Y的头像](https://p3-passport.byteacctimg.com/img/user-avatar/a58f6c2ca866ad38393667fc9adc5890~100x100.awebp)

](https://juejin.cn/user/4476867079846488)

[

![L_J_K的头像](https://p26-passport.byteacctimg.com/img/user-avatar/f0407cd64d913bfd3bffc65703f154e2~100x100.awebp)

](https://juejin.cn/user/1714893867714711)

[

![了乌鹿的头像](https://p26-passport.byteacctimg.com/img/user-avatar/5d747b168cb43d9834bce30f184bc5d8~100x100.awebp)

](https://juejin.cn/user/1821224286566759)

[

![新大陆的白风的头像](https://p9-passport.byteacctimg.com/img/user-avatar/6b722f7e99c89fd6872994dd2d1fbc49~100x100.awebp)

](https://juejin.cn/user/1082334819913486)

[

![玩脑筋百八十回的头像](https://p6-passport.byteacctimg.com/img/user-avatar/a5c482ba6e8fb09afbc057f4d5039441~100x100.awebp)

](https://juejin.cn/user/4063386545182237)

![[奸笑]](https://lf3-cdn-tos.bytescm.com/obj/static/xitu_juejin_web/img/jj_emoji_17.bcebf79.png)

[

![柒囍的头像](https://p3-passport.byteacctimg.com/img/user-avatar/14d7a354fe6c1f75b5bc03c6bee3f9a8~100x100.awebp)

](https://juejin.cn/user/1442978918573336)

[

![七七爱喝冰美式的头像](https://p9-passport.byteacctimg.com/img/user-avatar/e99efb02a6410bdc2af13183165fc72b~100x100.awebp)

](https://juejin.cn/user/2841573637504798)

加载更多评论