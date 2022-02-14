Free printing is one of the most attractive features of being an SCE member. The actual process of printing involves three main parts: Core-v4, AWS and a Quasar. Below is a high level diagram of the print system.

![LED Sign and Printer Diagram (sqs) drawio](https://user-images.githubusercontent.com/36345325/152918883-b037168d-aad5-4077-b18a-59bea72ab6bd.png)

## Explanation of Each Component
### Core-v4
It all begins on Core-v4's printing page:
![image](https://user-images.githubusercontent.com/36345325/152919936-f633c715-0782-48c2-b4d4-8ea5a79e5e58.png)

When the user drags and drops a file, we make use of the `FilePond` library ([docs](https://pqina.nl/filepond/)) in the frontend to grab the file's data. The use of the library in Core-v4 can be found in [`Core-v4/src/Pages/2DPrinting/2DComponents.js:32`](https://github.com/SCE-Development/Core-v4/blob/dev/src/Pages/2DPrinting/2DComponents.js#L32).

The frontend submits the print request to SCE's backend in [`Core-v4/src/APIFunctions/2DPrinting.js:80`](https://github.com/SCE-Development/Core-v4/blob/eedb33d5e9fc68ca48840d3fed900b927e00c07b/src/APIFunctions/2DPrinting.js#L80). For more information about Core-v4's code structure, check the respective [wiki page](https://github.com/SCE-Development/Core-v4/wiki/Our-Code-Structure#connecting-react-components-to-the-backend).

Core-v4's backend receives the request in [`Core-v4/api/peripheral_api/routes/Printer.js:24`](https://github.com/SCE-Development/Core-v4/blob/eedb33d5e9fc68ca48840d3fed900b927e00c07b/api/peripheral_api/routes/Printer.js#L24) which in turn sends the print request to AWS. The request is split into two parts, being S3 and SQS, more on that in the next section.

### AWS S3
S3 is used for storing the raw bytes of the user's file to be printed. Inside of the bucket...

TODO(evan) talk about s3 folder structure (`folder/`)
TODO(evan) create `tree` diagram of example files

### AWS SQS
TODO(evan) include schema of example message

### Quasar
TODO(evan) talk about docker container
TODO(evan) talk about env vars, probably after code gets merged

## Addressing Common Questions
### Why use AWS? Can't you just send the print request directly to Quasar?
TODO(evan) its cause of the vlan stuff

### [SCE-RPC](https://github.com/SCE-Development/sce-rpc) allowed us to print ([proof](https://github.com/SCE-Development/sce-rpc)). Why did we redesign it?
TODO(evan) hard to maintain
TODO(evan) look at that our code there vs here

