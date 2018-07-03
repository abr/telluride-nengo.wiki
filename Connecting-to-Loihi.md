If you're using an Intel provided Loihi, speak to them about connectivity. In that case you'll want
to perform the [installation instructions](https://github.com/abr/telluride-nengo/wiki/Installing-nengo_loihi) on the VM they provide.

1. To connect to the ABR Loihi, talk to Chris or Terry to get an account.
2. From your laptop, 
```bash
ssh user-name@192.168.167.35
```
3. You can then ssh into the loihi, if desired.
```bash
ssh 10.42.0.34
```
4. From there you can monitor jobs on the chip by running
```bash
sudo journalctl -f -u n2driverservice
```
See chris or terry for the sudo password.

5. At this point you want to open another terminal to the super host and follow the [installation instructions](https://github.com/abr/telluride-nengo/wiki/Installing-nengo_loihi), and then start running models!