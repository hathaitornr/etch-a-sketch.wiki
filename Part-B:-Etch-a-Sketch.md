### 1. Describe which sensors you are using as inputs and why.
- **Potentiometers**: drawing in both x-axis and y-axis
- **Button**: reset the canvas
- **Force Sensitive Resistor**: add random minions stickers onto canvas <br /><br />

### 2. In what format does the server expect the X & Y values from the Arduino?
The server expect a string, with a "," separation between x and y values<br />
```
var transmitData = [data.split(',')[0],data.split(',')[1]];
``` 
<br />

### 3. What else does the Arduino need to do? The sensorCode folder has an almost working example.
- Begin the serial connection with a baud rate of 115200<br />
``` Serial.begin(115200); ```

- Add sensor read outs<br />
``` int xPosition = analogRead(SENSORPINA);```<br />
``` int yPosition = analogRead(SENSORPINB);```

- Convert values into a string and combine them into a string that can be understood by **server.js**<br />
``` String combinedString = String(xPosition) + "," + String(yPosition) + "\r\n";```

- Send the string over serial<br />
``` Serial.println(combinedString.c_str());```

- Reset the screen function (write the reset message to the serial port)
``` 
    buttonState = digitalRead(buttonPin);
    if (buttonState == HIGH) {
      String reset = String("rst\r\n");
      Serial.println(reset);
    }
```
<br />

### 4. What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code? Why?
- x and y values would be the size of your canvas screen. 
- It is better to do this in **client.js** because only the Client has access to the canvas size.
```
// map the incoming 10-bit numbers to the height and width of the screen.
      var x0 = 0;
      var x1 = ctx.width;
      var y0 = 0;
      var y1 = ctx.height;
      newPosition[0] = map(newPosition[0], 0, 1023, x0, x1);
      newPosition[1] = map(newPosition[1], 0, 1023, y0, y1);
```
<br />

### 5. How often do you need to be sending data from the Arduino?
For the drawing, I send it when the user adjusts the potentiometers.<br />
For the minion sticker, I add a delay of 700 milliseconds.<br /><br />

### 6. Include a copy of the Arduino code, and a copy of your Server and client side code
- **Arduino Code**: [sensorCode.ino](https://github.com/hathaitornr/etch-a-sketch/blob/master/sensorCode/sensorCode.ino)
- **Server Code**: [server.js](https://github.com/hathaitornr/etch-a-sketch/blob/master/server.js)
- **Client Code**: [client.js](https://github.com/hathaitornr/etch-a-sketch/blob/master/public/client.js)