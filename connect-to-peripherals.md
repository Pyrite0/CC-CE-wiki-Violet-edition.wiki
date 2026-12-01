To wrap a peripheral from CC:EE use `cee.getPeripheral(pin)` where pin is the signal pin that the peripherals signal pin is connected by [[data cable]] to.

cee.getPeripheral() works differently when wrapping a peripheral through a [[data hub]], when doing so instead of `cee.getPeripheral(pin)` use `cee.getPeripheral({hubId, pin})`

***

Examples: 

In the case of connecting from computer to peripheral:

`name = cee.getPeripheral(1)` this wraps the peripheral connected to signal 1 as `name`

In the case of connecting from computer through data hub to a peripheral:
`name = cee.getPeripheral({0,1})` this wraps the peripheral connected to signal 1 of the connected data hub with id 0 as `name`