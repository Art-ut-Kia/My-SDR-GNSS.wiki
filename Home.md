*** My experimentations with SDR-GNSS

The following picture gather all the hardware required to operate the SDR-GNSS:

o	The core is the SDR itself with R820T2 tuner and RTL2832U USB interface. This item was purchased [here](https://www.amazon.fr/gp/product/B013Q94CT6/ref=ppx_yo_dt_b_asin_title_o03__o00_s00?ie=UTF8&psc=1).

o	The antenna that is delivered with the SDR is for TV reception. No chance to receive any GNSS signal with this one. A GNSS-dedicated antenna is mandatory. Moreover, the SDR tuner is not sensitive enough to cope with GNSS signals through a passive antenna. An amplified antenna (AKA active antenna) is necessary. I reused the antenna that was delivered with the [1st generation Piksi](https://www.kickstarter.com/projects/swiftnav/piksi-the-rtk-gps-receiver?ref=er2kv0) from [Swift Navigation](https://www.swiftnav.com/) that I bought for benchmarking purposes sometimes ago. An amplified GNSS antenna can also be bought from several cheap sources.

o	 The SDR doesn’t provide any DC current on its antenna port. It is therefore necessary to provide a power supply to the amplified antenna. This requires a [bias feed “T”](https://www.ebay.fr/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=1X+New+10MHz-6000MHz+3GHz+Radio+Frequency+Transformer+Bias+Feeder+Bias+Tee&_sacat=0) properly connected between the amplified antenna and the SDR tuner antenna port.

o	Last, some wires are necessary to pick some DC supply from an USB port ; and for [adapting the SDR tuner connector to the “T” RF connector](https://www.ebay.fr/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=MCX+M%C3%A2le+Fiche+To+SMA+M%C3%A2le&_sacat=0).


<img src="https://raw.githubusercontent.com/Art-ut-Kia/My-SDR-GNSS/master/Wiki%20Illustrations/GNSS_SDR.jpg" width="1000">