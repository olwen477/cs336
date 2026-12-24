# Unicode
1. 基础概念
   - 作用：映射字符 ↔ 整型码点；Unicode 17.0 范围：`0 ~ 159801`
   - 互转：
     - `ord("牛")` → 拿到字符的码点
     - `chr(29275)` → 用码点转回字符
   - 输出区别：
     - `repr()`：给程序员调试看的原始表示
     - `print()`：输出到终端的展示形式

2. 空字符 `\x00`（`chr(0)`）
   - 属于合法字符，会计入 `len()` 长度
   - 终端打印时不会显示占位
   ```python
   text = "this is a test" + chr(0) + "string"
   print(repr(text))   # 'this is a test\x00string'
   print(text)          # this is a teststring
   print(len(text))     # 21，空格、chr(0) 都统计在内
