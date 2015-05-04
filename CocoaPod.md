# CocoaPod hang
在使用`pod install --verbose`的过程中，经常卡在
```
$ /usr/bin/git pull --ff-only
```
这时候你可以忽略update repo, 加以下参数
```
pod install --verbose --no-repo-update
```
但这种方式就是，你本地的repo时陈旧的，无法得到library最新版本。仔细查了下文档，cocoapods spec repository存在｀~/.cocoapods/repos/master｀， 进入这个地址， 发现它本身就是一个git repository, 运行`git pull`, 然后使用上条命令就可以了。

# 重复载入Mantle
在项目使用了MTLFMDBAdapter， 然后再UT中对它进行测试，开始是这样

```
target 'SmartTravel' do
 pod 'MTLFMDBAdapter'
end

target 'SmartTravelTests' do
end
```

然后再test的时候就编译不过，于是改成这样

```
target 'SmartTravel' do
 pod 'MTLFMDBAdapter'
end

target 'SmartTravelTests' do
 pod 'MTLFMDBAdapter'
end
```

结果MTLModel被Inject两次(MTLFMDBAdapter依赖于Mantle)，｀isSubclassOfClass:｀出错, 通过以下的东西，知道时候cocoap的原因
* [Mantle](https://github.com/Mantle/Mantle/issues/217)
* [CocoaPod](https://github.com/CocoaPods/CocoaPods/issues/1411)

实际上，不需要在test target中再加入，随便加一个别的，让pod知道怎么找到header文件就可以了。Test依赖于App，会把相关的library自动注入
```
target 'SmartTravel' do
pod 'MTLFMDBAdapter'
end

target 'SmartTravelTests' do
pod 'OCMockito'
end
```
｀OCMockito｀实际上在项目中被没有用到，只是为了让pod知道怎么找到`MTLFMDBAdapter`的头文件等