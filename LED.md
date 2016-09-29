###Initialize the led
    var LED = require("../IO/LED");

Initialize new led in arduino object
`pin` is led activation pin in arduino
`this.serial` is serial comunication object for comunication with arduino
    
    this.led = new LED(pin, this.serial);
###Methods
Turn on led
    
    this.led.on();

Turn off led
    
    this.led.off(); 

