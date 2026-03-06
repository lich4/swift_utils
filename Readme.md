## IDA-Swift字符串解析插件

使用条件:
* 只处理Xcode编译Swift自然产生的二进制, 不考虑OLLVM
* 只处理字符串常量, 支持寄存器(2个连续寄存器)和栈(连续0x10内存)

```Swift
import Foundation

public func test() {
    NSLog("hello")
    NSLog("helloworld_helloworld")
    NSLog("❤️hello❤️")
    NSLog("❤️helloworld❤️helloworld❤️")
}
```

解析前伪代码
```objc
__int64 test()()
{
  NSLog(_:_:)(0x6F6C6C6568LL, 0xE500000000000000LL, &_swiftEmptyArrayStorage);
  NSLog(_:_:)(0xD000000000000015LL, 0x8000000000000A70LL, &_swiftEmptyArrayStorage);
  NSLog(_:_:)(0x1000000000000011LL, 0x8000000000000A90LL, &_swiftEmptyArrayStorage);
}
```

解析后伪代码
```objc
__int64 test()()
{
  NSLog(_:_:)("@swift(hello)", "@swift(hello)", &_swiftEmptyArrayStorage);
  NSLog(_:_:)("@swift(helloworld_helloworld)", "@swift(helloworld_helloworld)", &_swiftEmptyArrayStorage);
  NSLog(_:_:)("@swift(❤️hello❤️)", "@swift(❤️hello❤️)", &_swiftEmptyArrayStorage);
}
```
