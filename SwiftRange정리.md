```
let test = 1...10 // CountableClosedRange(1...10)

let test2 = 1..<10 // CountableRange(1..<10)

let test3 = "A"..."Z" // ClosedRange("A"..."Z")

let test4 = "A"..<"Z" // Range("A"..<"Z")
```
countable : Sequence protocol 적용되어 for문에서 바로 enumerated로 사용할 수 있다