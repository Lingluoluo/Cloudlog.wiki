在大多数情况下，这是由不遵循规范的adif文件引起的。
该文件必须包含` <EOH> `标记。标记表示“标题的结束”，并放置在文件的顶部，在标题文本之后。导入时将查找这个标签，如果标签不存在，导入将失败。

每行还需要用`<EOR>`标记结束。

如果你不能找出问题，在Github中提出一个issue。需要包括您遇到问题的adif文件。如果没有文件，就不可能知道导入失败的原因。
您的ADIF文件也可以在下面的在线验证器中进行验证:

https://www.rickmurphy.net/adifvalidator.html

http://hamclubs.info/adif-validator/