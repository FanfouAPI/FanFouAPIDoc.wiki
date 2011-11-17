OAuth认证中常见的错误
===========

* Invalid Consumer Key, 通常是应用的API Key指定错误或者没有指定
* Invalid Signature, 签名错误，**随后的内容里会返回详细的期望base\_string, 请认真比对base\_string的生成，这样能快速找到错误所在**