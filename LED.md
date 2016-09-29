#LED methods
    var LED = require("../IO/LED");
    
    //Initialize new led in arduino object
    this.led = new LED(pin, this.serial);
    
    //Turn on led
    this.led.on();

    //Turn off led
    this.led.off(); 

