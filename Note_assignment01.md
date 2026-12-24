1.Unicode

(1) 映射字符串和整型码点,范围是0-159801（Unicode 17.0），来回转换方法:
  ord("牛")
  chr(29275)
  输出方法
  repr()	返回便于程序员识别和调试的表示形式
  print()	将内容输出到终端

(2) 空字符串\\x00，合法也算长度，但是不占位置
text = "this is a test" + chr(0) + "string"
print(repr(text))   #'this is a test\x00string'
print(text)      # this is a teststring
print(len(text)) #21, 字符串的空格，chr(0) 也会被计算在内

