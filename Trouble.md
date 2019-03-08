```
let a = "ㄱ"
print(Unicode.Scalar(a))

func splitName(text: String) {
    let val = UnicodeScalar(String(text))?.value
    guard let value = val else { return }
    let x = (value - 0xac00) / 28 / 21 
    let i = UnicodeScalar(0x1100 + x) 
    print(i)
    print(i?.description)
}

splitName(text: "김")
```

```
Optional("\u{3131}")
Optional("\u{1100}")
Optional("ᄀ")
```

김에서 분리한 초성 자모 ㄱ와  
내가 정의해논 ㄱ의 유니코드 스칼라가 다르다.

찾아보니 한글 유니코드는 분류된다. 
- Hangul Jamo
- Hangul Compatibility Jamo
내가 정의해논 ㄱ은 Hangul Compatibility Jamo로 분류되었고,  
김에서 분리한 초성 자모 ㄱ은 Hangul Jamo로 분류되었다.  

해결책 : Array를 만들어 .. 몇번째 인덱스인지 확인하는 방법 사용 

- http://www.programminginkorean.com/programming/hangul-in-unicode/
