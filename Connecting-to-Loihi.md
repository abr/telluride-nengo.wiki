If you're using an Intel provided Loihi, speak to them about connectivity. In that case you'll want
to perform the [installation instructions](https://github.com/abr/telluride-nengo/wiki/Installing-nengo_loihi) on the VM they provide.

1. To connect to the ABR Loihi boards, talk to Chris or Terry to get an account.
   
    For Chris / Terry - Once you have created the user account:
    1. **On the super host:** Add the user's home directory to the NFS export list (`/etc/exports`). Copy and paste the previous lines and change the relevant portions of the entry. 
        An example line in the NFS export list is:
        ```bash
        /home/chris     10.42.0.34(rw,sync,no_root_squash,no_subtree_check)
        ```
    2. **On the super host:** Restart the NFS kernel using
        ```bash
        sudo systemctl restart nfs-kernel-server
        ```
   3. **On the Loihi board:** Add the NFS mount to the device's fstab (to load it when the board reboots). The fstab configuration is found in `/etc/fstab`, and an example line is:
        ```bash
        10.42.0.1:/home/chris       /home/chris      nfs auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0
        ```
   4. **On the Loihi board:** Reboot the board, and check that the NFS is properly mounted once the reboot is completed. If the NFS is not being properly mounted, try rebooting the board again, and if that fails, reboot the super host, and then reboot the board.

2. From your laptop, 

    ```bash
    ssh user-name@192.168.167.211
    ```
    You're now connected to the super host (`192.168.167.211`), which is interacting with two different Loihi setups, Nahuku and Wolf Mountain.

4. Add the ip address of the loihi to your hostfile. First edit the file:

    ```bash
    mkdir ~/.nxsdkconf
    echo $IP_ADDRESS > ~/.nxsdkconf/hostfile
    ```
    
    Where `$IP_ADDRESS` is `10.42.0.34` for Wolf Mountain or `10.42.0.100` for Nahuku, depending on which one you were assigned.

6. You can then ssh into the board you have been assigned to, if desired.
    Wolf Mountain:
    ```bash
    ssh abr-user@10.42.0.34
    ```
    password: `neuromorphs`

    Nahuku:
    ```bash
    ssh abr-user@10.42.0.100
    ```
    password: `neuromorphs`

7. From there you can monitor jobs on the chip by doing the following
    ```bash
    sudo journalctl -f -u n2driverservice
    ```
    This will let you see what the chip is doing (and if someone else is using it).

8. At this point you want to open another terminal to the super host (`192.168.167.211`) and follow the [installation instructions](https://github.com/abr/telluride-nengo/wiki/Installing-nengo_loihi), and then start running models.