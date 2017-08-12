The config.txt file is used to configure what VDJartnet sends on the 512 DMX channels

---

The first line contains the IP address to which you want to send the Art-Net data, if you are controlling lighting software on the same pc then use `127.0.0.1`

---

Subsequent lines are of the form:
`xxx~<VDJscript command>`
where xxx is a 3 digit channel number from 001 to 512 inclusive and <VDJscript command> is a VDJscript command as documented [[here|VDJscript Commands]]

---

An example config.txt with which you could start would be:

```
TODO: Add example config.txt
```