# Network Detector

Shows live whether the browser is online or offline.

## Run it

```bash
git clone https://github.com/hamzayar13/Network-Detector.git
cd Network-Detector
npm install
npm run dev
```

Vite prints the local address, usually http://localhost:5173. `npm run build` makes a production build and `npm run lint` checks the code.

## How it works

- It starts from `navigator.onLine`, then listens for the browser's `online` and `offline` events.
- To try it, turn off your network, or choose Offline in the Network tab of the browser's developer tools.
- "Online" means the device is connected to a network. The browser cannot promise that the internet beyond it works.
