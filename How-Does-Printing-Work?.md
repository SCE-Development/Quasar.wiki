Free printing is one of the most attractive features of being an SCE member. The actual process of printing involves three main parts: Core-v4, AWS and a Quasar. Below is a high level diagram of the print system.

![LED Sign and Printer Diagram (sqs) drawio (2)](https://user-images.githubusercontent.com/36345325/162102165-4c30d2ce-45c2-4e5e-8420-50acd07d9c7b.png)

## Explanation of Each Component
### Core-v4
It all begins on Core-v4's printing page:
![image](https://user-images.githubusercontent.com/36345325/152919936-f633c715-0782-48c2-b4d4-8ea5a79e5e58.png)

When the user drags and drops a file, we make use of the `FilePond` library ([docs](https://pqina.nl/filepond/)) in the frontend to grab the file's data. The use of the library in Core-v4 can be found in [`Core-v4/src/Pages/2DPrinting/2DComponents.js:32`](https://github.com/SCE-Development/Core-v4/blob/dev/src/Pages/2DPrinting/2DComponents.js#L32).

The frontend submits the print request to SCE's backend in [`Core-v4/src/APIFunctions/2DPrinting.js:80`](https://github.com/SCE-Development/Core-v4/blob/eedb33d5e9fc68ca48840d3fed900b927e00c07b/src/APIFunctions/2DPrinting.js#L80). For more information about Core-v4's code structure, check the respective [wiki page](https://github.com/SCE-Development/Core-v4/wiki/Our-Code-Structure#connecting-react-components-to-the-backend).

Core-v4's backend receives the request in [`Core-v4/api/peripheral_api/routes/Printer.js:24`](https://github.com/SCE-Development/Core-v4/blob/eedb33d5e9fc68ca48840d3fed900b927e00c07b/api/peripheral_api/routes/Printer.js#L24) which in turn sends the print request to AWS. The request is split into two parts, being S3 and SQS, more on that in the next section.

### AWS S3
The backend first uploads the user's PDF file to S3 under the `folder/` directory in the S3 bucket. The PDF is renamed to the value of JavaScript's `Math.random()`. This is a low effort way of preserving unique file names, avoiding collisions should two people upload a PDF with the same filename at the same time when printing. The S3 bucket contents in production look something like:

S3 is used for storing the raw bytes of the user's file to be printed. The contents of the S3 bucket in production can look like below:

```
folder/
├── 0.854692277548712.pdf
├── 0.23154321825084523.pdf
├── 0.8627400683900448.pdf
├── 0.9020074612697546.pdf
└── 0.4844380944000606.pdf
```

### AWS SQS
After uploading the PDF to S3, Core-v4's printing backend pushes a message to a Queue in Amazon's Simple Queue Service (SQS). Below is an example message pushed to the queue:

```json
{
  "location": "https://bucketname.s3.amazonaws.com/folder/0.4844380944000606.pdf",
  "fileNo": 0.4844380944000606,
  "copies": 1
}
```

### Quasar
Quasar polls SQS for Print requests every 10 seconds using Node's setInterval method ([`printer/PrintHandler.js:41`](https://github.com/SCE-Development/Quasar/blob/103aab08569d39e0daf81b0623c383b221ac7003/printer/PrintHandler.js#L41)). When a message is received it is the above format in the `AWS SQS` section. We extract the `fileNo` field and query S3 for a file found in the `folder/` directory, specifically `folder/<fileNo>.pdf`. The code to query S3 with said parameters is on [`printer/PrintHandler.js:50`](https://github.com/SCE-Development/Quasar/blob/103aab08569d39e0daf81b0623c383b221ac7003/printer/PrintHandler.js#L50). The pdf is then downloaded from S3 to the `/tmp` directory on the VM running Quasar.

Upon successful download, we use the `lp` command to print the PDF file to either the left or right printer ([printer/PrintHandler.js:59](https://github.com/SCE-Development/Quasar/blob/103aab08569d39e0daf81b0623c383b221ac7003/printer/PrintHandler.js#L59)). Finally, we delete the message from SQS to mark it printed ([`printer/PrintHandler.js:66`](https://github.com/SCE-Development/Quasar/blob/103aab08569d39e0daf81b0623c383b221ac7003/printer/PrintHandler.js#L66)). A todo is to also delete the file from S3, the logic to do so was omitted during initial development.

Quasar runs the print handler in a Docker container. The Dockerfile is found in [`printer/Dockerfile`](https://github.com/SCE-Development/Quasar/blob/103aab08569d39e0daf81b0623c383b221ac7003/printer/Dockerfile) and uses [drpsychick/airprint-bridge](https://hub.docker.com/r/drpsychick/airprint-bridge) as a base image. This is to set up CUPS, the program which is able to setup and send print requests to our HP printers. Upon starting the container, a bash script is ran which sets up the left and right printers ([here](https://github.com/SCE-Development/Quasar/blob/103aab08569d39e0daf81b0623c383b221ac7003/printer/what.sh)). The container relies on a `.env` file that must be created before running the container. The `.env` file has the IP addresses and names for the printers. For info on how to run the container, check out this repo's [README](https://github.com/SCE-Development/Quasar/blob/103aab08569d39e0daf81b0623c383b221ac7003/README.md).

## Addressing Common Questions
### Why use AWS? Can't you just send the print request directly to Quasar?
When the user connects to the SCE website (Core-v4), the website is running on a computer with a public IP address which our domain ([sce.sjsu.edu](https://sce.engr.sjsu.edu)) points to. While the computer is within SJSU's school network, it is in a special VLAN that doesn't allow it to communicate with the rest of the SJSU network. Below is a diagram of the network and our infrastructure:

![network diagram](https://user-images.githubusercontent.com/36345325/154609424-e864de66-9630-47b6-b441-9a0bc5290b83.png)

Therefore, Core-v4 is unable to reach the Quasar VM or the any of the SCE peripherals. This is where AWS comes in and "bridges the gap" between the two projects. For more information on VLANs, check out this [YouTube video](https://www.youtube.com/watch?v=jC6MJTh9fRE).

### [SCE-RPC](https://github.com/SCE-Development/sce-rpc) allowed us to print ([proof](https://github.com/SCE-Development/sce-rpc)). Why did we redesign it?
gRPC was a very cool idea for managing SCE peripherals, but became complicated to maintain and was intimidating to work on for new members. Comprare how much code it took to print in SCE-RPC with Quasar:

- SCE-RPC printing code: entire contents of [SCE-RPC/client/printing](https://github.com/SCE-Development/SCE-RPC/blob/4a2cd26f41be0e7b5366a0cf50b5a362aa6be8a6/client/printing), [SCE-RPC/client/printing](https://github.com/SCE-Development/SCE-RPC/blob/4a2cd26f41be0e7b5366a0cf50b5a362aa6be8a6/server/printing) and [SCE-RPC/client/printing](https://github.com/SCE-Development/SCE-RPC/blob/4a2cd26f41be0e7b5366a0cf50b5a362aa6be8a6/proto/print.proto)
- Quasar printing code: literally just [printer/PrintHandler.js](https://github.com/SCE-Development/Quasar/blob/103aab08569d39e0daf81b0623c383b221ac7003/printer/PrintHandler.js)

