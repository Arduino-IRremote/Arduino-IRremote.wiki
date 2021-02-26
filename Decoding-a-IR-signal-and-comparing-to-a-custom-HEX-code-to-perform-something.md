#Custom Hex Code recieve and performing an action 

Since `.decode(&results)` has been deprecated, it's not possible to use `results.value` to compare a raw HEX value 
in example:

     if (irrecv.decode(&results)){
      if (results.value == 0x1234){
        //Performs something
     }

IRrevieve.cpp.h module has the method **.decodedIRData.decodedRawData**  that makes possible a comparison between recived code and an internally  given HEX code as you can see in this snippet where different codes are used to turn ON/OFF the built in LED

    #include <IRremote.h>

    byte receiver = 7;
    
    IRrecv irrecv(receiver);
    decode_results results;
    
    void setup()
    {
        irrecv.enableIRIn();
        pinMode(13, OUTPUT);
        Serial.begin(9600);
        Serial.println("Ready to recieve signals");
    }
    
    void loop()
    { //If IR recieves a signal .decode() returns true
        if (irrecv.decode())
        {
            if (irrecv.decodedIRData.decodedRawData == 0xFE01BF40)
            {
                //Performs something
                Serial.println("Led ON");
                digitalWrite(13, HIGH);
            }
            else
            {
                if (irrecv.decodedIRData.decodedRawData == 0xFD02BF40)
                {
                    //Performs something
                    Serial.println("Led OFF");
                    digitalWrite(13, LOW);
                }
            }
        }
        irrecv.resume();
    }
    