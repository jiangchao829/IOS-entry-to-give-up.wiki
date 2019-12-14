# 禅与 Objective-C 编程艺术 （Zen and the Art of the Objective-C Craftsmanship）
## 条件语句
### 推荐:


if (!error) {

    return success;

}


### 不推荐:


if (!error)

    return success;


和


if (!error) return success;

## 尤达表达式
### 推荐:

if ([myValue isEqual:@42]) { ...

### 不推荐:

if ([@42 isEqual:myValue]) { ...
## nil 和 BOOL 检查
### 推荐:

if (someObject) { ...
if (![someObject boolValue]) { ...
if (!someObject) { ...

### 不推荐:

if (someObject == YES) { ... // Wrong
if (myRawValue == YES) { ... // Never do this.
if ([someObject boolValue] == NO) { ...

## 黄金大道
### 推荐:
- (void)someMethod {
    if (![someOther boolValue]) {

        return;

    }

    // Do something important
}
### 不推荐:

- (void)someMethod {

    if ([someOther boolValue]) {

        // Do something important

    }
}

## 复杂的表达式
当你有一个复杂的 if 子句的时候，你应该把它们提取出来赋给一个 BOOL 变量，这样可以让逻辑更清楚，而且让每个子句的意义体现出来。

BOOL nameContainsSwift  = [sessionName containsString:@"Swift"];

BOOL isCurrentYear      = [sessionDateCompontents year] == 2014;

BOOL isSwiftSession     = nameContainsSwift && isCurrentYear;

if (isSwiftSession) {

    // Do something very cool

}

### 推荐:

### 不推荐: