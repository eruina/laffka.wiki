![Laffka banner](https://raw.githubusercontent.com/eruina/laffka/master/app/static/img/banner.png)

## 1. [Introduction](https://github.com/eruina/laffka/wiki#introduction)
## 2. [Installation](https://github.com/eruina/laffka/wiki/Installation)
## 3. [Finding own .onion and setting vanity hiddenservice](https://github.com/eruina/laffka/wiki/Finding-and-setting-own-.onion)

## Introduction
Hello and welcome to **Laffka**, simple python store written in python+flask,
Application was developed with hidden service in mind after realisation, that customers cant withdraw money from [Valhalla market](valhallaxmn3fydu.onion), only vendors can.

I think this is very unfriendly, and I deem hiddenservice market places as a dumb idea at all. Centralized drug selling place, honeypot for LEOs. And exitscams.

Many would do perfectly fine with own small shop hidden somewhere in __onion land.__

Well, here it is, my solution - **Laffka**. Most important Laffkas feature is that one doesnt need daemons or blockchain to receive payments.

Payments go to the public bitcoin addresses, while private keys are stored in sqlite database, and can be later sweeped from any selfrespectable bitcoin wallet there are.

Bitcoin public and private addresses are generated from mnemonics in [__/app/config.py__ ](app/configuration.py),Remember, you HAVE to edit this file in order to run Laffka.


What **Laffka** does?

Laffka is simple way to list your stuff in .onion land of Tor. After sale has been made, vendor swipes private Wif keys into own wallet, like [Electrum](https://electrum.org/#home)

![Wif keys from Laffka console for sweeping](https://i.redd.it/pk1ue68bjge11.png)

![Sweeping into Electrum](https://i.redd.it/ww4yfzdijid11.png)

![Sweeping, part 2](https://i.redd.it/qmxol8g5hid11.png)