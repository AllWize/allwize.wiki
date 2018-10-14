The library currently only supports sending raw buffers of data or C-strings. Simply call the overloaded method `Allwize::send(...)` with the data you want to send:

```
uint8_t data[] = {0, 1};
allwize->send(data, 2);
```

Or:

```
const char * text = "HELLO";
allwize->send(text);
```
