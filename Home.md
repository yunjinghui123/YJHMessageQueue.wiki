
**YJHMessageQueue for iOS**

YJHMessageQueue 是一个用于消息队列中自定义view按一定时间显示的框架，可以自定义view，按照消息进入队列的先后顺序依次显示

**基本要求**
* 支持iOS8.0、macOS10.9以上
* 需使用XCode 8.0以上的版本进行编译

**安装**

一、cocoapods集成
1. 需安装cocoapods
2. 在podfile文件中加入 pod 'YJHMessageQueue',
3. podfile文件夹所在目录执行 pod install

二、将 YJHMessageQueue 文件夹拖入本地项目即可使用

**使用**

_**自定义view中协议的使用**_
1. 在自定义view的.h文件中导入 #import "YJHMessageQueueDelegate.h" 头文件，并遵守 <YJHMessageQueueDelegate> 协议
2. 在自定义view的.m文件中实现 YJHMessageQueueDelegate 协议的方法
- (void)showOperationViewDuration:(dispatch_time_t)during isFinish:(void (^)(BOOL))isFinish
3. 在协议方法中写自定义view的动画效果，在动画完成后回调 isFinish(YES)
详情参加demo中的 YJHScrollDemo滚动动画效果 和YJHTranslationDemo平移动画效果

_**消息队列的使用**_
1. 在接受消息的地方导入 #import "YJHMessageQueue.h"
2. 创建 YJHMessageQueueManger 对象 [[YJHMessageQueueManger alloc] init];
3. 将自定义view 添加到视图上面
4. 在接受消息的地方创建 YJHMessageOperation 对象

[[YJHMessageOperation alloc] initWithAnimationView:self.translationView duration:i];

并将 YJHMessageOperation 对象添加进 YJHMessageQueueManger 对象中的 operationQueue

例如：

YJHMessageOperation *operation = [[YJHMessageOperation alloc] initWithAnimationView:self.scrollView duration:i];
[self.manager.operationQueue addOperation:operation];

就可以集成了。