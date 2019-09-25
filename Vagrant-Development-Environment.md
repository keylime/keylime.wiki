Vagrant is of course required, so grab the relevant version from https://www.vagrantup.com/downloads.html

Fork the [keylime repository](https://github.com/keylime/keylime/) and clone it and then grab the [ansible-keylime-tpm-emulator](https://github.com/keylime/ansible-keylime-tpm-emulator) repository to your local machine.

![](https://i.imgur.com/2tPkVXk.png)

    git clone git@github.com:<your_github_username>/keylime.git
    git clone git@github.com:keylime/ansible-keylime-tpm-emulator.git

Change into the new repository:

    cd ansible

Set up git:

    git config --global user.name "Your Name"
    git config --global user.email "yourname@example.com"

Set up upstream origin

    git remote add upstream git://github.com/keylime/keylime.git

Now change into the ansible role

    cd ../ansible-keylime-tpm-emulator
    
Run Vagrant with ansible provision flag:

    vagrant up --provision

Wait until the machine is provisioned with no failures during this process.

Now open the Vagrantfile and add the following line:

    config.vm.synced_folder "/home/<your_username/repos/keylime", "/root/keylime_dev", type: "sshfs"

A complete example:

```
Vagrant.configure("2") do |config|
   config.vm.box = "fedora/30-cloud-base"
   config.vm.synced_folder "/home/luke/repos/keylime", "/root/keylime-dev", type: "sshfs"
   config.vm.provider "libvirt" do |vb|
     vb.random :model => 'random'
     vb.memory = "4096"
     vb.cpus = "4"
   end
end
```

If you have not already guessed it, `/home/luke/repos/keylime` would be the location of where you cloned the fork of keylime you made earlier. 

Note: Should you wish you can also increase memory / cpus or add port forwarding should you wish to.

Run the following command to implement the new Vagrant configuration changes

    vagrant reload

So let's recap what we have done

* We have installed Vagrant
* We made a fork of the keylime repository and then cloned this repository and ansible-keylime-tpm-emulator to our local machine.
* We then called `vagrant up` to bring up a Virtual Machine and provision the ansible role.
* We made changed to our `Vagrantfile` to mount the local keylime repository on our machine, into `/root/keylime-dev` within the Virtual Machine and we called `vagrant reload`

At this point, we now have a VM installed with all the needed dependencies.

Lets now connect to the machine:

    vagrant ssh

Now should you just wish to run Keylime, you can do so right away.

Change to root user:

    sudo su -

Start the TPM
```
chmod +x /root/keylime/swtpm2_scripts/init_tpm_server
chmod +x /root/keylime/swtpm2_scripts/tpm_serverd
install -c /root/keylime/swtpm2_scripts/tpm_serverd /usr/local/bin/tpm_serverd
install -c /root/keylime/swtpm2_scripts/init_tpm_server /usr/local/bin/init_tpm_server
/usr/local/bin/tpm_serverd

export TPM2TOOLS_TCTI="tabrmd:bus_name=com.intel.tss2.Tabrmd"
pkill -HUP dbus-daemon

sed -i 's/.*ExecStart.*/ExecStart=\/usr\/sbin\/tpm2-abrmd --tcti=mssim/' /usr/lib/systemd/system/tpm2-abrmd.service
systemctl daemon-reload
systemctl enable tpm2-abrmd
systemctl start tpm2-abrmd
```

Run the following to test the TPM is set up correctly:

tpm2_getrandom 8

Start the verifier, registrar and agent:

`keylime_verfifer`
`keylime_registrar`
`keylime_agent`


PENDING>......................








