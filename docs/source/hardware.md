## Connecting to a serial port

The port is set in the session file: `STIMULATOR = ArduinoDigitimer(port="/dev/ttyACM0")`.

> **Troubleshoot** (the Arduino is not recognized or the port name changed)
>
> 1. Unplug the Arduino, plug it back in (directly or through the hub), then list the ports:
>
> ```bash
> ls /dev/ttyACM* /dev/ttyUSB* /dev/serial/by-id/ 2>/dev/null
> ```
>
> 2. Or with Python (shows which device is the Arduino):
>
> ```python
> from serial.tools import list_ports
> for p in list_ports.comports():
>     print(p.device, "|", p.description, "|", p.hwid)
> ```
>
> 3. Copy the path into the session file. Prefer the `/dev/serial/by-id/...` path behind a hub, because it does not change with the plug order.
> 4. If the open fails with "Permission denied": `sudo usermod -aG dialout $USER`, then log out and back in.
> 5. Test the wiring without a participant (DS8R output disabled): `python src/shared/stimulator.py <port>`

## Arduino hardware layout

One byte is sent over USB serial and sets all lines at once. A line is activated by its byte value, and every other line is low.

| Box label* | Code channel | Byte that raises it | Binary | Arduino pin | Used for | BNC → Biopac |
|---|---|---|---|---|---|---|
| D0 | 1 | 1   | `00000001` | D9  | Shock trigger (DS8R), 10 ms pulse    | A → input *(fill in)* |
| D1 | 2 | 2   | `00000010` | D10 | Audio marker, high while audio plays | B → input *(fill in)* |
| D2 | 3 | 4   | `00000100` | D2  | Copy of each shock, same pulse as D0 | C → input *(fill in)* |
| D3 | 4 | 8   | `00001000` | D3  | unused | – |
| D4 | 5 | 16  | `00010000` | D4  | unused | – |
| D5 | 6 | 32  | `00100000` | D5  | unused | – |
| D6 | 7 | 64  | `01000000` | D6  | unused | – |
| D7 | 8 | 128 | `10000000` | D7  | unused | – |
| – | – | – | – | D8 | Scanner TTL **input** (never driven); the Arduino sends `'T'` on serial at each rising edge | – |

\* Box labels come from the box's own labelling, not from the code. Channel, byte and pin come
from the sketch (`outPins = {9,10,2,3,4,5,6,7}`, `PORTB`/`PORTD` writes).

- **Combining lines:** add the byte values. A shock is 1 + 4 = **5**, then **0** after 10 ms. Audio on is **2**, audio off is **0**. `0` means all lines low.
- **Pins:** they are not in numerical order, because of the sketch's `outPins` array, so always go through the byte and channel.
- **Verification:** `python src/shared/stimulator.py <port>` raises the audio line, then fires 3 shocks. D1 must go high, and D0 and D2 must pulse together. This confirms the three channels we use, not D3–D7.

- **Pin 8 is the scanner TTL input.** It is never driven, and the Arduino sends `'T'` on serial at each rising edge.
- **Pins 0 and 1 are the USB serial pins.** The sketch never writes to them.
- **Shock and audio never overlap.** `0` = all lines low.


# Arduino code 

```

int outPins[] = {9,10,2,3,4,5,6,7};//Data out pins
int trgPin = 8; //Pin for trigger input
bool trgState;
bool prevTrgState;

void setup() {
  

  for (int i=0;i<8;i++)
  {
    pinMode(outPins[i],OUTPUT);
    digitalWrite(outPins[i],LOW);
  }

  pinMode(trgPin,INPUT);
  trgState = (PINB & (1<<PINB0));
  prevTrgState = trgState;
  Serial.begin(115200);
}

void loop() {

 trgState = (PINB & (1<<PINB0));
 if (trgState && !prevTrgState)
 {
    Serial.write('T');
 }
 prevTrgState = trgState;

  if(Serial.available())
  {
    uint8_t incomingByte = Serial.read();
    PORTD = (PORTD & B00000011) | (incomingByte & B11111100);
    uint8_t shiftedBits = (incomingByte & B00000011) << 1;
    PORTB = (PORTB & B11111001) | shiftedBits; 
  }
}
```


# Response box or controller connected to PsychoPY

>Troubleshoot 

1. See the error message in the terminal. If the response box is not connected, diagnostic info will appear.
2. If you get a "user not in group" run: 
```
groups                      # does the list contain "input"?
sudo usermod -aG input $USER
```
- Quit, and come back 

# Find port names on linux 

#
```
ls /dev/ttyACM* /dev/serial/by-id/ /dev/serial/by-path/ 2>/dev/null
```

Find the Arduino port name
`ls -l /dev/serial/by-id/`

### Connection to keyboard or joystick 

Joystick: pyglet.input.get_joysticks() lists devices on its own and takes no path. The practical equivalent is the name filter you already have: joystick_name="Teensyduino". For the exact name, run the self-test or cat /proc/bus/input/devices and read the N: Name= lines.


### Trouble shooting keyboard/response box connection

ls -l /dev/input/by-id/




