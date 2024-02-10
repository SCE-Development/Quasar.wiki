Free printing is one of the most attractive features of being an SCE member. The actual process of printing involves three main parts: Core-v4, AWS and a Quasar. Below is a high level diagram of the print system.
![Quasar Architecture](https://github.com/SCE-Development/Quasar/assets/36345325/ccab6933-7e2a-456d-b9b6-eea65e122b77)



## Explanation of Each Component
### Clark
It all begins on Clark's printing page:
<img width="1631" alt="image" src="https://github.com/SCE-Development/Clark/assets/36345325/fbe3f496-68f2-41c0-b421-66b3c4b208b5">

When the user drags and drops a file, we make use of a `<form>` and file `<input>` in the frontend to grab the file's data. The use of the library in Clark can be found in [`src/Pages/2DPrinting/2DPrinting.js:303`](https://github.com/SCE-Development/Clark/blob/2c0f17151bd984b5d2764e3239948b291e38c028/src/Pages/2DPrinting/2DPrinting.js#L303).

The frontend submits the print request to SCE's backend in [`src/APIFunctions/2DPrinting.js:80`](https://github.com/SCE-Development/Core-v4/blob/eedb33d5e9fc68ca48840d3fed900b927e00c07b/src/APIFunctions/2DPrinting.js#L80). For more information about Clark's code structure, check the respective [wiki page](https://github.com/SCE-Development/Core-v4/wiki/Our-Code-Structure#connecting-react-components-to-the-backend).

Clark's backend receives the request in [`Clark/api/peripheral_api/routes/Printer.js:44`](https://github.com/SCE-Development/Clark/blob/2c0f17151bd984b5d2764e3239948b291e38c028/api/peripheral_api/routes/Printer.js#L44) which in turn sends the print request to Quasar though an SSH Tunnel.


### Specifying Which Pages to Print
Its important to note that it is the Clark frontend that handles the logic for splitting up the pdf if the user wants to print specific pages. For example if the user wants to only print page 1, 3 and pages 5-9, they would input `1,3,5-9` in the pages input.

Clark then creates a new pdf file with those pages and sends that customized pdf to Quasar to print.

### Quasar
Quasar recieves the print request in [printer/server.py:122](https://github.com/SCE-Development/Quasar/blob/92be6088399a18cb1022493fb4fa721d694b55bf/printer/server.py#L122). The incoming Print request looks like:

```json
{
  "raw": "base64 encoded file data",
  "copies": 1
}
```
- `raw` is the actual pdf file, encoded in base64. This is a huge string.
- `copies` is an integer which specified how many copies of the pdf file should be printed.

The Quasar server writes the pdf file to the local `/tmp` directory on [`printer/server.py:148`](https://github.com/SCE-Development/Quasar/blob/92be6088399a18cb1022493fb4fa721d694b55bf/printer/server.py#L148) and then prepares a print command.

Upon successful download, we use the `lp` command to print the PDF file to either the left or right printer ([`printer/server.py:92`](https://github.com/SCE-Development/Quasar/blob/92be6088399a18cb1022493fb4fa721d694b55bf/printer/server.py#L92)). Finally, we delete the file from `/tmp` in  [`printer/server.py:156`](https://github.com/SCE-Development/Quasar/blob/92be6088399a18cb1022493fb4fa721d694b55bf/printer/server.py#L156)

Quasar runs the print handler in a Docker container. The Dockerfile is found in [`printer/Dockerfile`](https://github.com/SCE-Development/Quasar/blob/92be6088399a18cb1022493fb4fa721d694b55bf/printer/Dockerfile) and uses [drpsychick/airprint-bridge](https://hub.docker.com/r/drpsychick/airprint-bridge) as a base image. This is to set up CUPS, the program which is able to setup and send print requests to our HP printers. Upon starting the container, a bash script is ran which sets up the left and right printers ([here](https://github.com/SCE-Development/Quasar/blob/92be6088399a18cb1022493fb4fa721d694b55bf/printer/what.sh)). The container relies on a `.env` file that must be created before running the container. The `.env` file has the IP addresses and names for the printers. For info on how to run the container, check out this repo's [README](https://github.com/SCE-Development/Quasar/blob/103aab08569d39e0daf81b0623c383b221ac7003/README.md).


