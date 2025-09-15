# Roomba Discovery

This is a simple tool to discover Roomba robots on the network.

## Usage
Change the `ROOMBA_BLID` in the index.ts file to your Roomba's BLID and run the following command:

```bash
npm i
npm run start:node
```

or

```bash
bun i
bun start:bun
```

Add more targets to the `BASE_TARGETS` array in the index.ts file to search on more networks, if you find necessary.

## Notes
Written to debug the discovery of Roomba robots for the homebridge-roomba plugin. But it's made for simple use here. Inspired by:
https://github.com/homebridge-plugins/homebridge-roomba
https://github.com/koalazak/dorita980
