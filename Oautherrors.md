OAuth认证中常见的错误
===========

* Invalid Consumer Key, 通常是应用的API Key指定错误或者没有指定
* Invalid Signature, 签名错误，**随后的内容里会返回详细的期望base\_string, 请认真比对base\_string的生成，这样能快速找到错误所在**
* 同样的程序，有时返回Invalid Signature又是则正常，通常是因为签名字符串中包含有"+", 如果有"+"则签名错误，否则正确，签名字符串中的"+" 应该转换成"%2B".