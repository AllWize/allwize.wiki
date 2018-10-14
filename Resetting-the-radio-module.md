The RC1701HP-OSP radio module by RadioCrafts supports two different reset methods: GPIO-based and configuration-based (of course, you can always reset the module by removing power using a transistor or similar approach).

In practice, the recommended method is to use the GPIO approach. The AllWize K1 board wire the module reset GPIO to pin 7 in the Arduino shield header. That GPIO is normally active, taking it down for a minimum of 250ns resets the module. The AllWize library supports this method by providing the reset GPIO in the constructor and calling the `AllWize::reset()` method.

```
#define RESET_PIN 7
AllWize * allwize;

setup() {
    allwize = new AllWize(&Serial, RESET_PIN);
    allwize->reset();
}

loop() {}
```
