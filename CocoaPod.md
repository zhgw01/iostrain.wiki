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