## Add argparse
create a file called `test.py` with the below contents:
```py
import argparse

parser.add_argument("--sce", help="here is some help text for what this argument does")

args = parser.parse_args()

print(args)
pritn(args.sce)
```

1. what does `python test.py -h` do?
1. what does `python test.py --sce hello` do?

### ar

## Add logging

## Run a mock printing command

## Delete files after printing

## Add Prometheus Metrics
Follow the below tutorial, make a separate api.

https://www.youtube.com/watch?v=x3bSuGH8R28&pp=ygUScHJvbWV0aGV1cyBmYXN0YXBp

After doing so discuss with Evan on what metrics we care about 

## Talk to the printer via SNMP
Before doing so, install OpenVPN on your computer:
```
brew install --cask openvpn
```

Evan will make a file so you can connect to the SCE network to query the printer's metrics like:

- ink level
- pages printed

## Create PrintJob Class
todo evan will explain this

## Finalize logic for printing
1. recieve page
1. save page locally to disk
1. ensure snmp connection can be established to printers
1. query printer for ink level
1. send pages to printer with highest ink level
1. delete file after print successful
1. if we couldnt connect to either printer, dont do anything
