## My environment

* Fedora 36
* CPU: 11th Gen Intel i7-1165G7 (8) @ 4.700GHz
* GPU: Intel TigerLake-LP GT2 [Iris Xe Graphics]

On the [Framework's Fedora 36 guideline](https://guides.frame.work/Guide/Fedora+36+Installation+on+the+Framework+Laptop/108), the following step is added.

> There is also one optional workaround needed to get the best suspend battery life, which is setting "nvme.noacpi=1" in your kernel parameters. In Fedora, you can do this by running the following command: sudo grubby --update-kernel=ALL --args="nvme.noacpi=1"

According to the Hack News [1], the setting improves the suspend power usage like this.

> Following our setup guides for Ubuntu 22.04 and Fedora 36 (https://guides.frame.work/c/Framework_Laptop#Section_How-to) we see around 0.8%/hour on 11th Gen and around 0.4%/hour on 12th Gen Framework Laptops in s0ix.


## References

* [1] https://news.ycombinator.com/item?id=31442480

