![epdiy-open-book](https://user-images.githubusercontent.com/2692928/138875957-53f58df8-ce8f-46f6-b5ed-a12371e4b852.jpg)
_EPDiy PCB V6 with a 6" eink display_

EPDiy is a project I discovered on Hackaday some months ago and it really blow up my mind. I never though you could control parallel epapers this way using [I2S protocol in LCD master transmitting mode](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/i2s.html). 
But there it is working for [many supported epapers](https://github.com/vroland/epdiy).

The complex part is to order and build a EPDiy PCB something that requires a bit of experience in electronic manufacturing. Because many providers like JLC and others will deliver most of the things already mounted, but I heard that part of them have to be soldered by hand. And that dealing with this surface mounted components requires some skills to get it to work.

I will go through this way and update this with the relevant information. Once the EPDiy PCB is working and you select what epaper you want to use then building your own Epub reader using this repository is quite straight-forward. You need:

* A 3.7 volt Lithium Ion battery. 2000 or 3000 mAh should be enough to get your device long days running.
* 3 simple push buttons (From free GPIOs and connected with a resistance pull-up to 3.3 V)
* 1 On/Off switch (Optional)
* A supported 8 data lines parallel epaper (>=800x600 better but any resolution will do)

That's all hardware requirements. The free GPIOs we used to test are referenced in [platformio.ini](https://github.com/atomic14/diy-esp32-epub-reader/blob/main/platformio.ini) (environment: epdiy)
I've used like you can see on the picture an open format since I want to test another einks with my only EPDiy board. But is possible also to design a closed case that looks more compact.

### Where to buy the ebook epaper displays

I buy them mostly from Aliexpress. But be aware that it's kind of lottery. You never really know if the epaper is new, refurbished or it was collected from some factory garbage.
Be careful to select one of the [EPDiy supported einks](https://github.com/vroland/epdiy#join-the-discussion). And take care with the extras announced. As an example the epaper shown in the picture above was announced as "New 6 inch epaper with touch ED060XC5(LF)" and it does not have touch.
That simple FPC cable it's just a front light. There are mostly no specifications, so you got no clue what voltage it needs to turn on the LEDs. After much testing I discovered that [sending the frontlight](https://twitter.com/martinfasani/status/1452250444722581506) 15 volt with a 220 Ohm resistance it works out so the 5 LEDs should be in parallel and each consumes aprox. 2.7 v.
Did a reclaim in Aliexpress and got back half of the 40 dollars spent. Buy the cheapest ones!
As you can see is a bit of luck so the less to loose the better.