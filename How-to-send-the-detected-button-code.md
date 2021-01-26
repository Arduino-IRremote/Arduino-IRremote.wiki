Using an infrared receiver with an Arduino containing the bellow code, you will be able to send the same detected code with the library.

The expected output for each pressed button is e.g.:

```c
irsend.sendNEC(0x47, 0x11);
irsend.sendSAMSUNG(0x47, 0x11);
```

Arduino code to detect pressed buttons:

```c
#include <IRremote.h>

int IR_RECEIVE_PIN = 11;

void setup() {
  Serial.begin(9600);
    IrReceiver.begin(IR_RECEIVE_PIN, ENABLE_LED_FEEDBACK); // Start the receiver, enable feedback LED, take LED feedback pin from the internal boards definition
}

void loop() {
  if (IrReceiver.decode()) {
    switch(IrReceiver.decodedIRData.protocol) {
      case RC5: printDemo("sendRC5"); break;
      case RC6: printDemo("sendRC6"); break;
      case NEC: printDemo("sendNEC"); break;
      case SONY: printDemo("sendSony"); break;
      case PANASONIC: printDemo("sendPanasonic"); break;
      case JVC: printDemo("sendJVC"); break;
      case SAMSUNG: printDemo("sendSAMSUNG"); break;
      case WHYNTER: printDemo("sendWhynter"); break;
      case LG: printDemo("sendLG"); break;
      case SHARP: printDemo("sendSharp"); break;
      case DENON: printDemo("sendDenon"); break;
      case LEGO_PF: printDemo("sendLegoPowerFunctions"); break;
      default:
        IrReceiver.printIRResultShort(&Serial);
    }
    
    IrReceiver.resume();
  }
}

void printDemo(const char *functionName){
  Serial.print(functionName);
  Serial.print("(0x");
  Serial.print(IrReceiver.decodedIRData.address, HEX);
  Serial.print(", 0x");
  Serial.print(IrReceiver.decodedIRData.command, HEX);
  Serial.println(");");
}
```


Using the detectd code:

```c
#include <IRremote.h>

int SEND_BUTTON_PIN = 12;

void setup()
{
    IrSender.begin(true); // Enable feedback LED,
}

void loop() {
  // Send the code:
  IrSender.sendSAMSUNG(0x47, 0x11);
    
  // Wait 10 seconds to send it again:
  delay(10000);
}
```