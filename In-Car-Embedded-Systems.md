## In Car Embedded Systems

The In-Car embedded systems are a mixture of custom printed circuit boards using the [STM32F4 Discovery Processors](https://www.st.com/content/st_com/en/products/evaluation-tools/product-evaluation-tools/mcu-eval-tools/stm32-mcu-eval-tools/stm32-mcu-discovery-kits/stm32f4discovery.html) and proprietary systems. 
Proprietary systems are in use for the battery monitoring system (BMS), motor controllers, and the maximum power point trackers (MPPTs).

Proprietary Systems: 

* [Dilithium MPPTs](https://www.dilithiumpower.com/products/photon-1)
* [Orion BMS](https://www.orionbms.com/products/orion-bms-original/)
* [Tritium Motor Controllers](https://tritium.com.au/products/wavesculptor22-motor-inverter/)

## Gen5 CAN Layout


![](https://raw.githubusercontent.com/UCSolarCarTeam/Epsilon-Embedded-Software/master/Documentation/References/Gen5CanLayout.png)


#### Notes

A proprietary system is a system that was bought from an outside source and contains software that we don't make changes to. 
The reason we have an Aux BMS is because the Orion BMS does not give enough information to suit our needs.

https://www.orionbms.com/products/orion-bms-original - BMS Datasheet

[TRI88.004v4-Users-Manual.pdf](https://github.com/UCSolarCarTeam/Epsilon-Embedded-Software/blob/master/Documentation/References/TRI88.004v4-Users-Manual.pdf) - Motor Controller Datasheet

https://www.dilithiumpower.com/ - MPPT Datasheet

[Gen5CanLayout.png](https://github.com/UCSolarCarTeam/Epsilon-Embedded-Software/blob/master/Documentation/References/Gen5CanLayout.png)