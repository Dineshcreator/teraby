# Teraby — Automatic Dustbin DIY Project Kit

Interactive single-page store and simulator for the **Teraby Automatic Dustbin DIY Project Kit**.

## Features
- **Interactive Dustbin Simulator**: Move your cursor or drag the distance slider to test the HC-SR04 ultrasonic sensor, watch the SG90 servo-actuated lid open (`85°`) and auto-close after 3 seconds, and toggle **X-Ray Internals** to inspect the internal microcontroller and wiring.
- **Interactive Circuit Signal Explorer**: Trace the 4-stage pipeline from ultrasonic echo sensing to PWM servo actuation.
- **Component Inspector & Specs**: Inspect every included kit component with pin mappings, roles, and filterable technical specifications.
- **WhatsApp Direct Ordering**: Configure kit edition and quantity with live total calculation, message preview, and instant WhatsApp checkout.

## Configuration
Open `index.html` and edit the `STORE` object near the bottom of the file to set your WhatsApp number and pricing:

```js
const STORE = {
  whatsappNumber: "919XXXXXXXXX", // country code + digits only, e.g. 919876543210
  productName: "Automatic Dustbin DIY Project Kit",
  price: 1299,
  assembledAddon: 300,
  currency: "INR"
};
```
