[<<<< Menu >>>>](../README.md)

#  שיעור שביעי - שלט רחוק וגלאי IR 

<br><br>


### כדי להשתמש בשלט רחוק עלינו להוסיף ספריית IRremote.h:

#### - יש לבחור את מנהל הספריות בצד שמאל.
#### - לרשום בחיפוש: "IRremote" ולהתקין את הספרייה המתאימה.
#### - ללחוץ על "install" ולהמתין עד לסיום ההתקנה.

![image001](data/image001.png)
<br><br>

### שרטוט ממסמך ה- Specification של לגלאי ה-IR:

![image002](data/image002.jpg)
<br><br>


### הקוד לזיהוי הסיפרה '1' - יש להוסיף לחצנים נוספים:

```cpp
#include <IRremote.hpp>

const uint8_t RECV_PIN = 11;

void setup()
{
    Serial.begin(9600);
    // Start the receiver with LED feedback enabled.
    IrReceiver.begin(RECV_PIN, ENABLE_LED_FEEDBACK);
    Serial.println("IR Receiver Initialized...");
}

void loop()
{
    if (IrReceiver.decode())
    {
        uint32_t receivedValue = IrReceiver.decodedIRData.decodedRawData;
        Serial.print("Received: 0x");
        Serial.println(receivedValue, HEX);
        // Ignore repeat frames when a button is held down.
        if (!(IrReceiver.decodedIRData.flags & IRDATA_FLAGS_IS_REPEAT))
        {
            if (receivedValue == 0xF30CFF00)
            {
                Serial.println("You pressed '1' :)");
            }
        }
        IrReceiver.resume(); // Prepare to receive the next frame.
    }
}
```

<br><br>

###  מה עוד אפשר לעשות: 
- להדליק ולכבות לדים.
- סיסמת רצף מספרים.
- פסנתר אלחוטי.

<br><br>

### שימו לב שלנגינה בעזרת השלט יש להשתמש בפונקציה הבאה:

```cpp
void playNote(uint16_t freqHz, uint16_t durMs)
{
  IrReceiver.stopTimer();          // free the timer used by the IR receiver
  tone(BUZZ_PIN, freqHz);          // start note
  delay(durMs);                    // note length (blocks and IR is paused here)
  noTone(BUZZ_PIN);                // stop note
  IrReceiver.restartTimer();       // resume IR receiving
}
```

<br><br>
<br><br>

[<<<< Menu >>>>](../README.md)