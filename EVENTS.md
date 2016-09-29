###LED
#####Methods

`led.on` -> `LED_[PIN]_H`

`led.off` -> `LED_[PIN]_L`

###Button
#####Events

`BUTTON_[PIN]_H` -> `button.on("pressed", function())`

`BUTTON_[PIN]_L` -> `button.on("released", function())`

###Relay
#####Methods

`relay.on` -> `RELAY_[PIN]_H`

`relay.off` -> `RELAY_[PIN]_L`


###NFC
#####Events

`NFC_[CARD-ID]` -> `nfc.on('read', function(cardId))`



