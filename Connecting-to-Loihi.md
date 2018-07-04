If you're using an Intel provided Loihi, speak to them about connectivity. In that case you'll want
to perform the [installation instructions](https://github.com/abr/telluride-nengo/wiki/Installing-nengo_loihi) on the VM they provide.

1. To connect to the ABR Loihi boards, talk to Chris or Terry to get an account.
2. From your laptop, 

    ```bash
    ssh user-name@192.168.167.211
    ```
    You're now connected to the super host, which is interacting with two different Loihi setups, Nahuku and Wolf Mountain.

3. Add conda to your path by editing your .bashrc. Start the editor using the following:

    ```bash
    pico ~/.bashrc
    ```

    Then add this line at the end:

    ```bash
    export PATH=/opt/miniconda3/bin:$PATH
    ```

    Save and close the file.  Now close that terminal and open a new one (or ssh back in).

4. Add the ip address of the loihi to your hostfile. First edit the file:

    ```bash
    mkdir ~/.nxsdconf
    pico ~/.nxsdconf/hostfile
    ```
    
Type the ip address into the file: `10.42.0.34` for Wolf Mountain or `10.42.0.100` for Nahuku, depending on which one you were assigned.

5. Create a new conda environment with the following command:

    ```bash
    conda create --name loihi python=3.5.5
    ```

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

8. At this point you want to open another terminal to the super host and follow the [installation instructions](https://github.com/abr/telluride-nengo/wiki/Installing-nengo_loihi), and then start running models.