# CyberShop

Plan a Tesla service visit with CyberShop, an independent repair shop serving Irvine and Orange County, California. The plugin helps you compare the shop's services, get ready for a visit, and find the right page or phone number.

## What you can ask

- "Which CyberShop services cover a charging issue and a used car inspection?"
- "What should I have ready for a CyberShop pre-purchase inspection?"
- "Does CyberShop do body and collision repair?"
- "Where is the CyberShop video for viewing Tesla alerts in Service Mode?"

## What is inside

- **One skill, `prepare-service-visit`.** It tells Claude how to compare services and build a visit checklist.
- **One connector, CyberShop.** It runs on CyberShop's own server, mcp.cybershop.la, and has five read-only tools: list services, get service details, get a service request link, get contact information, and get the Service Mode video. No account or sign-in is needed.

After you add the plugin in Claude, open its Connectors tab and connect CyberShop.

## Limits

The plugin gives public information only. It does not diagnose a car, quote a price, book a time, send a request, take payment, dispatch a truck or connect to your Tesla. You send a request yourself on the CyberShop website, and the shop confirms the details with you.

## Data

Claude sends the connector a tool name and, for some calls, a service category such as "inspection". The tools have no fields for your name, phone number, VIN, location or payment data, and the connector does not receive your conversation. It keeps no customer database. The hosting provider may keep ordinary server logs, such as IP address and request time. The plugin runs no scripts or hooks and sends data nowhere else.

## Help

[Setup](https://cybershop.la/claude-connector/) · [Support](https://cybershop.la/claude-connector/#support) · [Privacy notice](https://cybershop.la/privacy/) · (818) 324-2624

CyberShop is an independent repair shop. It is not affiliated with Tesla, Inc. or Anthropic.
