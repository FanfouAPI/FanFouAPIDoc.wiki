test

>返回值

>>json格式

```javascript
describe("Jasmine", function() {
  it("makes testing JavaScript awesome!", function() {
    expect(yourCode).toBeLotsBetter(u"测试中文");
  });
});
```

```json
{
"request":"/statuses/show.json?id=OkBUI7A90Ew",
"error": u"中文."
}```

