# Một số regexthường dùng để tìm và thay thế
+ `\b$`: 1 ký tự cuối dòng \b là đại diện 1 ký tự và $ là là cuối dòng
+ \w+: chuỗi ký tự gồm chữ và số
+ \l: ex: Bar -> bar.
+ \u: ex: bar -> Bar.
+ \L: ex: BAR -> bar.
+ \U: ex: bar -> BAR.

***

![](https://resources.jetbrains.com/help/img/idea/2021.2/changing_character_with_regex.png)

### Group
+ ( … ): Group các ký tự regex đại diện cho một group
+ $n: ex: $1 đại diện cho group đã được tìm kiếm
ex: tìm kiếm vs regex: \stitle="(.*)?"\s*(/>*) -> `(.*)? = $1` và `(/>*)  = $2`

***

![](https://resources.jetbrains.com/help/img/idea/2021.2/replace_with_regex.png)

# Một số phím tắt thần thánh