The infrastructure to print pages from the SCE website works well to control other peripherals. Writing to the LED sign is slightly simpler than printing and only involves Core-v4, AWS SQS and a Quasar. Below is a high level diagram of the sign messaging system.

![LED Sign Diagram](https://user-images.githubusercontent.com/36345325/162104804-d4667b69-9638-4cae-98b3-ec8ab6deeb59.png)




To demonstrate the functionality of the LED sign, let's start at Core-v4's webpage to update the sign.

Let's fill out the led sign page with the below content:
![example request](https://user-images.githubusercontent.com/36345325/161461545-769e5526-c507-4bcf-9975-ea421dd9fd04.png)

## Pushing Messages to SQS
After the user submits data to update the sign, Core-v4's backend pushes
 a message to a Queue in Amazon's Simple Queue Service (SQS).
 Below is an example message pushed to the queue:
```json
{
    "scrollSpeed": 25,
    "backgroundColor": "#0000FF",
    "textColor": "#00FF00",
    "borderColor": "#FF0000",
    "text": "Welcome to SCE!",
}
```
- **Note:** the range of the `scrollSpeed` field is `0-50`



## The Physical LED Sign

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

the sign would show the message with the below colors:

<p align="center">
  <img src="https://user-images.githubusercontent.com/36345325/161461855-a7701f00-4d12-4072-bd71-72e102e4dd52.png" />
</p>

