The infrastructure to print pages from the SCE website works well to control other peripherals. Writing to the LED sign is slightly simpler than printing and only involves Core-v4, AWS SQS and a Quasar. Below is a high level diagram of the sign messaging system.

![LED Sign Diagram](https://user-images.githubusercontent.com/36345325/162104804-d4667b69-9638-4cae-98b3-ec8ab6deeb59.png)




To demonstrate the functionality of the LED sign, let's start at Core-v4's webpage to update the sign.
## Explanation of Each Component
### Core-v4
A request is made through Core-v4's led sign page:

<div align="center">
<img src="https://user-images.githubusercontent.com/36345325/161461545-769e5526-c507-4bcf-9975-ea421dd9fd04.png" alt="example request" width="800"/>
</div>



When the user fills out the required fields and hits submit, it will make a post request to the SCE backend in [`Core-v4/src/APIFunctions/LedSign.js:53`](https://github.com/SCE-Development/Core-v4/blob/35c35ea63dfdbddb0ed2e95b1034e8ff37873990/src/APIFunctions/LedSign.js#L53). For more information about Core-v4's code structure, check the respective [wiki page](https://github.com/SCE-Development/Core-v4/wiki/Our-Code-Structure#connecting-react-components-to-the-backend).

Core-v4's backend recieves the request in [`Core-v4/api/peripheral_api/routes/LedSign.js:22`](https://github.com/SCE-Development/Core-v4/blob/35c35ea63dfdbddb0ed2e95b1034e8ff37873990/api/peripheral_api/routes/LedSign.js#L22) which sends the update sign request to AWS SQS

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

