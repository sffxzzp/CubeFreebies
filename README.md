# CubeFreebies

由于手机版网页登录新增了人机验证机制，原有登录方式已无法继续使用。目前我已完成对客户端登录流程的技术分析，并实现了新版登录方案，现已可以正常使用。

Because the mobile web login page has introduced a human verification mechanism, the previous login method is no longer functional. I have completed a technical analysis of the client-side login process and implemented a new login solution, which is now working properly.

不过该方案涉及对客户端协议的研究与实现，因此暂不对外公开，敬请理解。 

However, since this approach involves client protocol research and implementation, it will not be made public at this time. Thank you for your understanding.

------

[CubeIdler](https://github.com/sffxzzp/CubeIdler) 失效之后的替代工具。与 CubeIdler 不同，只需要网络访问，不需要方块游戏客户端。

An alternative to CubeIdler after it stopped working. Unlike CubeIdler, it only requires network access and does not need the game client.

## 功能 / Features

* [x] 自动获取并打开每日宝箱，获取帐号经验
	* Automatically open daily cases and gain account EXP
* [x] 自动获取免费游戏列表并领取帐号里未拥有的免费游戏（触发限制时自动退出）
	* Fetch free game list and claim titles not yet owned (exit when rate-limited)
* [x] 登录后获取帐号积分信息
	* Fetch account points after login
