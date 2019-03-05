Note: No longer needed for F29 and greater. Instead go to [IMA Setup steps](https://github.com/keylime/python-keylime/wiki/IMA-Demo-setup-steps)

The following guide outlines the steps required to compiled a Fedora 28 Kernel with IMA active. 

The `root` account is used for simplicity. 

Grab the `fedpkg` app

`# dnf install packager-tools`

Get the kernel source

`fedpkg co -a kernel`

Create a branch for your new kernel

`git checkout -b ima_kernel origin/f28`

Get the build dependencies installed

`dnf builddep kernel.spec`

Edit the `kernel.spec` file add make the following change:

```
-# define buildid .local
+%define buildid .ima_kernel
```

Populate the needed values into `kernel-local`

```
# cat kernel-local
# This file is intentionally left empty in the stock kernel. Its a nicety
# added for those wanting to do custom rebuilds with altered config opts.
CONFIG_IMA=y
CONFIG_IMA_MEASURE_PCR_IDX=10
CONFIG_IMA_LSM_RULES=y
CONFIG_IMA_NG_TEMPLATE=y
CONFIG_IMA_DEFAULT_TEMPLATE="ima-ng"
CONFIG_IMA_DEFAULT_HASH_SHA1=y
CONFIG_IMA_DEFAULT_HASH="sha1"
CONFIG_IMA_WRITE_POLICY=y
CONFIG_IMA_READ_POLICY=y
CONFIG_IMA_KEYRINGS_PERMIT_SIGNED_BY_BUILTIN_OR_SECONDARY=y
```

Run fedpkg srpm

`fedpkg srpm`

Towards the end you will see the exact name generated from fedpkg

```
# fedpkg srpm
Wrote kernel-4.15.3-300.my_kernel.fc28.src.rpm
```

Run the `fast-build.sh` script, passing in the src.rpm as the only arg.

`# ./scripts/fast-build.sh x86_64 kernel-4.15.3-300.my_kernel.fc28.src.rpm`

Change into the rpmbuild dir:

`# cd /root/rpmbuild/RPMS/x86_64`

Install the kernel sources

`dnf update kernel*.rpm`

## Grub Set up

Now the kernel is available to use, we need to set up various grub options

Verify the default kernel, is our new kernel

```
grubby --default-kernel
/boot/vmlinuz-4.19.3-300.ima_kernel.fc28.x86_64
```

We now need to set some rootflag options as follows:

`grubby --args="rootflags=i_version dolvm ima_tcb ima_appraise=fix ima_appraise_tcb" --update-kernel /boot/vmlinuz-4.19.3-300.ima_kernel.fc28.x86_64`

Ensure those have taken effect

```
grubby --info /boot/vmlinuz-4.19.15-200.ima_kernel.fc28.x86_64
index=0
kernel=/boot/vmlinuz-4.19.3-300.ima_kernel.fc28.x86_64
args="ro no_timer_check console=tty1 console=ttyS0,115200n8 net.ifnames=0 biosdevname=0 LANG=en_US.UTF-8 rootflags=i_version ima_tcb dolvm ima_appraise=fix ima_appraise_tcb"
root=UUID=9804bde3-6886-44b3-b186-08cea532bbed
initrd=/boot/initramfs-4.19.3-300.ima_kernel.fc28.x86_64.img
title=Fedora (4.19.3-300.ima_kernel.fc28.x86_64) 28 (Cloud Edition)
```

Edit `/etc/fstab` and make an `iversion` entry

```
cat /etc/fstab # add defaults

#
# /etc/fstab
# Created by anaconda on Wed Apr 25 06:09:58 2018
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
#
UUID=9804bde3-6886-44b3-b186-08cea532bbed /                       ext4    defaults,iversion        1 1
```

Now reboot the machine, and you should see `ascii_runtime_measurements` is populated

```
[root@localhost ~]# head /sys/kernel/security/ima/ascii_runtime_measurements
10 1d8d532d463c9f8c205d0df7787669a85f93e260 ima-ng sha1:0000000000000000000000000000000000000000 boot_aggregate
10 fb8f064de6c692300a2a95b587d634f770c8443f ima-ng sha1:9d0ea4909d6575c795bc44304e10e1ad946a9401 /usr/lib/systemd/systemd
10 9decc71c00f0358e53a9175bb830eb96b4f2f917 ima-ng sha1:e72a9c090fc81a95fd33474c0b95571b544c7961 /usr/lib64/ld-2.27.so
10 7f8e9a50d05bb5ecc9d705c925cb15fed28696cd ima-ng sha1:72536f158d24644adeb47c04e92ba5c9ed769b03 /usr/lib/systemd/libsystemd-shared-238.so
10 9074e2f90b250d396247ea37bb4849d772d7cf48 ima-ng sha1:74388d008c872c591d044a42a70976b13d00b1dd /etc/ld.so.cache
10 008eda89553bcdae118a5127601728c6269caaa9 ima-ng sha1:3dfe67f567422215d8f7529ed78c890e98d63dee /usr/lib64/librt-2.27.so
10 a6d37202c6daf91a63f30b498bf513b3689261e3 ima-ng sha1:2d3cefb39ab16ec5515859bdb479358b687b7074 /usr/lib64/libseccomp.so.2.3.3
10 4acb16029fd8b45d57a1895d0cd4d4403b7dd4ff ima-ng sha1:7de9c045f90f7ffece822394be6a620bf6deb1d4 /usr/lib64/libselinux.so.1
10 925337232b5078e233a9d9386b91608dcdbd4763 ima-ng sha1:d162a590d078fcf37342b56823dbe96901ebd2a4 /usr/lib64/libmount.so.1.1.0
10 bc972002fbc8c9a4e3c715711d41b6a7ca11c5ff ima-ng sha1:8fb16503f233480617758fb97e100ca621da11b2 /usr/lib64/libblkid.so.1.1.0
```

Verify IMA is loaded

```
dmesg |grep -i ima:
[    1.558619] ima: No TPM chip found, activating TPM-bypass!
[    1.560511] ima: Allocated hash algorithm: sha1
```

## Set up Keylime Demo

```
# demo/demo_setup.sh -i -p .

demo/demo_setup.sh -i -p .
INFO: Using Keylime directory: /root/python-keylime/.

==================================================================================
				Updating Fedora packages
==================================================================================
Last metadata expiration check: 0:48:38 ago on Wed 16 Jan 2019 05:23:04 PM UTC.
Dependencies resolved.
Nothing to do.
Complete!

==================================================================================
				Installing IMA policy
==================================================================================
cp: overwrite '/etc/ima/ima-policy'? y
INFO: Restart required to enable IMA!

==================================================================================
				Generating IMA whitelist
==================================================================================
Writing whitelist to /root/python-keylime/keylime/whitelist.sh with sha1sum...
Creating whitelist for init ram disk
extracting /boot/initramfs-4.16.3-301.fc28.x86_64.img
extracting /boot/initramfs-4.19.3-300.ima_kernel.fc28.x86_64.img
```

Kill the running `tpm_server` with `pkill -x tpm_server`

Run `python-keylime/ima_stub_service/installer.sh`

Enable the service:

`systemctl enable tpm_emulator.service`

Start the service

`systemctl start tpm_emulator.service`

Check the service (you should see it compiled a hash list)

```
[root@localhost ~]# systemctl status tpm_emulator.service
● tpm_emulator.service
   Loaded: loaded (/etc/systemd/system/tpm_emulator.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2019-01-17 14:27:34 UTC; 9min ago
 Main PID: 15519 (tpm_with_ima.sh)
    Tasks: 3 (limit: 4915)
   Memory: 262.2M
   CGroup: /system.slice/tpm_emulator.service
           ├─15519 /bin/bash /usr/local/bin/tpm_with_ima.sh
           ├─15525 tpm_server
           └─15547 /usr/bin/python2.7 /usr/bin/keylime_ima_emulator

Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash ffffffffffffffffffffffffffffffffffffffff for /tmp/tmpysMw8f
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash cf0b49572eb50cdb476feab380a314697b259ff4 for /tmp/tmpysMw8f
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash 22a6722b84082f2f1d601dd1b386cc062fd1ccf1 for /var/lib/keylime/cv_ca/client-private.pem
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash 7a234f811fbd04aade986cdab591611d6fc11477 for /root/python-keylime/keylime/whitelist.sh
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash bec665ef7b9e4b3f4e8e2359c46127b49c316949 for /root/exclude.txt
[root@localhost ~]# systemctl status tpm_emulator.service
● tpm_emulator.service
   Loaded: loaded (/etc/systemd/system/tpm_emulator.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2019-01-17 14:27:34 UTC; 9min ago
 Main PID: 15519 (tpm_with_ima.sh)
    Tasks: 3 (limit: 4915)
   Memory: 262.2M
   CGroup: /system.slice/tpm_emulator.service
           ├─15519 /bin/bash /usr/local/bin/tpm_with_ima.sh
           ├─15525 tpm_server
           └─15547 /usr/bin/python2.7 /usr/bin/keylime_ima_emulator

Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash ffffffffffffffffffffffffffffffffffffffff for /tmp/tmpysMw8f
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash cf0b49572eb50cdb476feab380a314697b259ff4 for /tmp/tmpysMw8f
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash 22a6722b84082f2f1d601dd1b386cc062fd1ccf1 for /var/lib/keylime/cv_ca/client-private.pem
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash 7a234f811fbd04aade986cdab591611d6fc11477 for /root/python-keylime/keylime/whitelist.sh
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash bec665ef7b9e4b3f4e8e2359c46127b49c316949 for /root/exclude.txt[root@localhost ~]# systemctl status tpm_emulator.service
● tpm_emulator.service
   Loaded: loaded (/etc/systemd/system/tpm_emulator.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2019-01-17 14:27:34 UTC; 9min ago
 Main PID: 15519 (tpm_with_ima.sh)
    Tasks: 3 (limit: 4915)
   Memory: 262.2M
   CGroup: /system.slice/tpm_emulator.service
           ├─15519 /bin/bash /usr/local/bin/tpm_with_ima.sh
           ├─15525 tpm_server
           └─15547 /usr/bin/python2.7 /usr/bin/keylime_ima_emulator

Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash ffffffffffffffffffffffffffffffffffffffff for /tmp/tmpysMw8f
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash cf0b49572eb50cdb476feab380a314697b259ff4 for /tmp/tmpysMw8f
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash 22a6722b84082f2f1d601dd1b386cc062fd1ccf1 for /var/lib/keylime/cv_ca/client-private.pem
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash 7a234f811fbd04aade986cdab591611d6fc11477 for /root/python-keylime/keylime/whitelist.sh
Jan 17 14:36:15 localhost.localdomain tpm_with_ima.sh[15519]: extending hash bec665ef7b9e4b3f4e8e2359c46127b49c316949 for /root/exclude.txt
```

Change `require_ek_cert` to `False` in `/etc/keylime.conf` 

Start the cloud node, verifier and registrar and then perform:


`keylime_tenant -v 127.0.0.1 -t 127.0.0.1 -k /var/lib/keylime/cv_ca/localhost.localdomain-private.pem --uuid <UID> --whitelist /root/python-keylime/keylime/whitelist.sh --exclude /root/exclude.txt`


