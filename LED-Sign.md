
## Reading Messages from SQS


## Forwarding messages to the LED Sign

On the sign, the received message translates to the command:
```
./sce_sign.exe \
 --set-speed <speed> px/vsync \
 --set-background-color <background color>
 --set-font-color <font color> \
 --set-border-color <border color> \
 --set-font-filename ./10x20.bdf \
 --set-brightness 66% \
 --set-text <text here>
```

## Example Request
Let's filling out the led sign page with the below content:
![example request](https://user-images.githubusercontent.com/36345325/161461545-769e5526-c507-4bcf-9975-ea421dd9fd04.png)


Pressing send, the sign would show the message with the below colors:

<p align="center">
  <img src="https://user-images.githubusercontent.com/36345325/161461855-a7701f00-4d12-4072-bd71-72e102e4dd52.png" />
</p>
