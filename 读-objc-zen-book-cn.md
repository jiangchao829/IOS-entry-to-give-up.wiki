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
