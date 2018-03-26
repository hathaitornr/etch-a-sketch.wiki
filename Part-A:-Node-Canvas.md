### 1. Where in this code does the drawing occur?
The drawing occurs in **Client.js** inside the code below:

```
socket.on('new-pos', function(newPosition) { // handling new sensor values
      console.log('drawing');
      if(firstMessage){ // if its the first message store that value as previous
        firstMessage=false;
        previousPosition=newPosition;
      }else{ // any other message we use to draw.
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';
        ctx.fillStyle = ctx.strokeStyle = COLOUR;
        ctx.lineWidth = radius;
        ctx.beginPath();  //begin a drawing
        ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
        ctx.lineTo( newPosition[0],  newPosition[1]); // to
        ctx.stroke(); // and only draw a stroke
        previousPosition=newPosition; // update to the new position.
       }
    });
```

### 2. What are the inputs to the drawing function?
The inputs are from the Arduino **sensorCode.ino**
```
    int xPosition = analogRead(SENSORPINA);
    int yPosition = analogRead(SENSORPINB);
      
    // combine them into a string that can be understood by server.js
    String combinedString = String(xPosition) + "," + String(yPosition) + "\r\n";
      
    // send the string over serial
    Serial.println(combinedString.c_str());
```
These inputs from Arduino are sent to the serial port 115200<br />
The **server.js** reads data from the serial port and emits a 'new-pos' event to the **Client.js** using
```
    var transmitData = [data.split(',')[0],data.split(',')[1]];
    io.emit('new-pos', transmitData);
```

### 3. How can the screen be cleared?
When **server.js** receives 'rst' value from the the serial port, it emits a 'reset' event to the **Client.js** using
Client.js then leverages ctx.clear() to remove all strokes from the canvas.
```
if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }
```
The **Client.js** then use ```ctx.clear()``` to remove all the drawings on the canvas.
```
socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
```