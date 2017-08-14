The config.txt file is used to configure what VDJartnet sends on the 512 Art-Net channels

---

The first line contains the IP address to which you want to send the Art-Net data, if you are controlling lighting software on the same pc then use `127.0.0.1`

---

Subsequent lines are of the form:
`xxx~<VDJscript command>`
where xxx is a 3 digit channel number from 001 to 512 inclusive and <VDJscript command> is a VDJscript command as documented [[here|VDJscript Commands]]

---

An example config.txt with which you could start would be:
```
127.0.0.1
TODO: Add example channels to this example
```

---

Advanced Settings (not necessary for most users)
------------------------------------------------

---

You can control the timing of the packets that are sent using the `+C` and `+T` options which are of the form `+C50`

The `+C` option controls how often the plugin scans for new values, the default is 50ms. 

The `+T` option controls how many packets are skipped before an unchanged packet is sent, when a value changes causes a packet to be sent immediately but otherwise packets are not send until the number of packets configured by this option have been skipped, the default is 10 packets.

Adjusting these parameters could help if your PC runs slowly when the plugin is running, or if your lighting software cannot keep up with the data rate. Adjusting the skip option could also be useful if the lighting software is not on the same PC and you are sending packets over a network connection.