## Objective C
- Objective C에서 substring은 index값이 unsinged integer 값이다
 
```
NSString *test = @"ABCDEFG";
NSString *resultFrom = [test substringFromIndex:1];
NSString *resultTo = [test substringToIndex:1];
NSLog(@"From : %@ | To : %@", resultFrom, resultTo);
// From : BCDEFG | To : A
```

## Swift3
- Swift에서 substring은 String.Index를 사용한다
- String의 substring을 사용하기 위해서는 Foundation이 import되어야한다

```
let str = "ABCDEFG"
let resultFrom = str.substring(from:str.index(str.startIndex , offsetBy: 1))
let resultTo = str.substring(to:str.index(str.startIndex , offsetBy: 1))
print("From : \(resultFrom) | To : \(resultTo)")
// From : BCDEFG | To : A
```
