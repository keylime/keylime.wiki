The following guide will set up a Vagrant VM based Development Environment. It will also guide you into using the Keylime Ansible role that will install Keylime along with a TPM Software Emulator. 

## Get Vagrant

Vagrant is of course required, so grab the relevant version from https://www.vagrantup.com/downloads.html

You will also need a provider here. Windows and MacOS users are likely going to find it easier to use VirtualBox:

https://www.virtualbox.org/wiki/Downloads

Linux users can also use libvirt, this requires a bit more set up (KVM/QEMU etc) and the approaches are different based on which Distribution you use. 

https://developer.fedoraproject.org/tools/vagrant/vagrant-libvirt.html

You will also need a Vagrant plugin to sync your local folder into the VM. You can install `sshfs` by running:

    vagrant plugin install vagrant-sshfs

Another option is to use NFS 

https://www.vagrantup.com/docs/synced-folders/nfs.html

## Set up repositories and get the ansible role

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

## Run `vagrant up`

Run Vagrant with ansible provision flag:

    vagrant up --provision

* Note, you might need to pass a provider flag (with either virtualbox or libvirt):

    vagrant up --provision --provider libvirt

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

And then run

    vagrant reload

To refresh the changes.

## Working with a local repository 

If you have not already guessed it, `/home/luke/repos/keylime` would be the location of where you cloned the fork of keylime you made earlier. This is where you [will work on code and make pull requests](https://github.com/keylime/keylime/blob/master/CONTRIBUTORS.md)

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

Run the following to test the TPM is set up correctly:

    tpm2_getrandom 8

Start the verifier, registrar and agent:

`keylime_verfifer`

`keylime_registrar`

`keylime_agent`

Note: Its best to run each of the above in a different terminal (so three terminals).

Alternatively if you have code changes you want to try (staged in your local forked repository), build a new version of keylime:

    python3 setup.py install

And then run the same keylime services again as above.

## Running IMA

Now you have your new shiny Keylime running, you want to see it working. If so the [following will be a good intro to Keylime](https://keylime-docs.readthedocs.io/en/latest/user_guide/runtime_ima.html). One change to the procedure outlined in the Docs. You will need to run an [ima_stub_service](https://github.com/keylime/keylime/tree/master/ima_stub_service). The reason for this is because we have a software TPM emulator. Unlike a hardware TPM , as software TPM is not available in early boot, so the IMA sub system does not see a TPM device to extend its measurements into. The `ima_stub_service` replicates this functionality for us.

    cd keylime/ima_stub_service

    installer.sh

    systemctl enable tpm_emulator.service

    systemctl status tpm_emulator.service

An example of what you should see when running the `status` command above

![](https://i.imgur.com/WxxHvQr.png)

You can now provision your `whitelist.txt` and see IMA running.



