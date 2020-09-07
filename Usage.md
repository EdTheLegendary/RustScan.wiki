Here are some things you may want to do with RustScan!

# Multiple IP Scanning
You can scan multiple IPs using a comma separated list like so:

```
rustscan 127.0.0.1,0.0.0.0
```

# Host Scanning
RustScan can also scan hosts, like so:

```
➜ rustscan www.google.com, 127.0.0.1
Open 216.58.210.36:1
Open 216.58.210.36:80
Open 216.58.210.36:443
Open 127.0.0.1:53
Open 127.0.0.1:631
```
