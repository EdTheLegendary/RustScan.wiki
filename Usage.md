# 🤸 Usage

The help menu can be accessed with `rustscan --help`. For a list of "things you may want to do", check out:

[https://github.com/RustScan/RustScan/wiki/Things-you-may-want-to-do-with-RustScan-but-don't-understand-how](https://github.com/RustScan/RustScan/wiki/Things-you-may-want-to-do-with-RustScan-but-don't-understand-how)

## ⚠️ WARNING

By default, RustScan scans 3000 ports per second.

This may cause damage to a server or make it very obvious you are scanning the server, thus triggering an unwelcome response like having your IP address blocked.

There are 2 ways to deal with this:

1. Decrease batch size:
   `rustscan -b 10` will scan 10 ports per second.
2. Increase timeout:
   `rustscan -T 5000` means RustScan will try any port in the current batch for up to 5 seconds before starting the next batch of ports.

You can use both of these at the same time, to make it as slow or as fast as you want. A fun favourite is 65535 batch size with 1 second timeout. Theoretically, this scans all 65535 ports in 1 second.

**Please** do not use this tool against sensitive servers. It is designed mainly for Capture the Flag events, not real world servers with sensitive data.