To wrap a peripheral from CC:EE use `cee.getPeripheral(pin)` where pin is the signal pin that the peripheral is connected by [[data cable|Data Cables]] to.

cee.getPeripheral() works differently when wrapping a peripheral through a [[data hub|Data Hubs]], when doing so instead of `cee.getPeripheral(pin)` use `cee.getPeripheral({hubId, pin})` where hubId is the id of the hub. See the data hub's page for how to find it's id and how to connect it to a computer.

You can connect other CC:T peripherals by placing a [[signal port|Signal Ports]] facing into the peripheral and connecting to the signal port with a data cable. Make sure the signal port has enough power before trying to wrap a peripheral using it.

***

Examples: 

In the case of connecting from computer to peripheral:

`name = cee.getPeripheral(1)` this wraps the peripheral connected to signal 1 as `name`

In the case of connecting from computer through data hub to a peripheral:

`name = cee.getPeripheral({0,1})` this wraps the peripheral connected to signal 1 of the connected data hub with id 0 as `name`