This wiki tracks known implementations of QUIC. See also our [Tools listing](Tools). Current [interop status](https://docs.google.com/spreadsheets/d/1D0tW89vOoaScs3IY9RGC0UesWGAwE6xyLk0l4JtvTVg/edit?usp=sharing); make sure you are looking at or editing the correct tab.

Please add your implementation below. Keep sorted alphabetically. Also, if possible, please set up a public server and publish its details below, so others can try and interoperate with your code.

## DNS over QUIC

The following stacks implement the DoQ draft.

### [quicdoq](https://github.com/private-octopus/quicdoq)

DoQ implementation based on [Picoquic](https://github.com/private-octopus/picoquic). Provides a client and server library, a very basic test client, and an equally basic test server that merely relays DNS queries to a UDP server.

- **Language:** C
- **Version:** draft-00
- **Roles:** client and server libraries, test client, test server
- **Supported Quic Protocol IDs:** `0xff00001d`, `0xff00001c`
- **Supported DoQ ALPN:** doq-h00
- **Public server:**
  - TBD