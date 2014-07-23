When setting up and using Pennyworth you may encounter an error message. Here
are some common ones with explanations and resolutions:

* [Missing Backing File](#missing-backing-file)
* [Missing Image](#missing-image)
* [Missing Domain](#missing-domain)
* [Missing Monitor Socket](#missing-monitor-socket)
* [Virtualbox Provider Used](#virtualbox-provider-used)
* [Permission Denied](#permission-denied)
* [Unpackaging Failure](#unpackaging-failure)


## Missing Backing File

### Message

```
Call to virDomainCreateWithFlags failed: invalid argument: Backing file
'/var/lib/libvirt/images/base_opensuse13.1_kvm_vagrant_box_image.img' of image
'/var/lib/libvirt/images/vagrant_1391007286.img' is missing.
```

### Explanation

This means that Vagrant tried to start a system which has
`/var/lib/libvirt/images/vagrant_1391007286.img` set as its disk device and
`/var/lib/libvirt/image/base_opensuse13.1_kvm_vagrant_box_image.img` set as its
backing file in its libvirt config. This backing file is gone.

### Fix

  1. Remove the image using the image without backing image. For example:

         vol-delete /var/lib/libvirt/images/vagrant_1391007286.img

  2. Undefine the libvirt domain you removed the image from. For example:

         virsh -c qemu:///system undefine vagrant_1391007286

  3. Remove the domain ID from Vagrant. For example:

         rm -rf my-definitions/vagrant/.vagrant/machines/master/

## Missing Image

### Message

```
Call to virDomainCreateWithFlags failed: Failed to open file
'/var/lib/libvirt/images/vagrant_1391007286.img': No such file or directory
```

### Explanation

This means that the image configured as a disk for a libvirt domain is missing.

### Fix

  1. Undefine the libvirt domain that was using it. For example:

         virsh -c qemu:///system undefine vagrant_1391007286

  2. Remove the domain ID from Vagrant. For example:

         rm -rf machinery/pennyworth/vagrant/.vagrant/machines/master/

## Missing Domain

### Message

```
Bringing machine 'master' up with 'libvirt' provider...
/home/tux/.vagrant.d/gems/gems/fog-1.10.0/lib/fog/libvirt/requests/compute/list_domains.rb:9:in
`lookup_domain_by_uuid': Call to virDomainLookupByUUID failed: Domain not found:
no domain with matching uuid 'a2e94afb-d0f0-4742-9596-16027d027f2b'
(Libvirt::RetrieveError)
```

### Explanation

This means that the domain that Vagrant is trying to use has been undefined in
libvirt (it is gone).

### Fix

Remove the domain ID from Vagrant. For example:

    rm -rf my-definitions/vagrant/.vagrant/machines/master/

## Missing Monitor Socket

### Message

```
Call to virDomainCreateWithFlags failed: monitor socket did not show up: No such
file or directory
```

### Explanation

This error can have several causes and basically appears due to the monitor
socket not being available. From looking at the guest logs there is no
indication about any problem on the guest side, however the sporadic appearance
of this issues suggests that it could be a [timing
issue](https://bugzilla.redhat.com/show_bug.cgi?id=987088) that manifest itself
in situations of high system load.

### Fix

Rerun the `pennyworth up <system>` command.

## VirtualBox Provider Used

### Message

```
Vagrant could not detect VirtualBox! Make sure VirtualBox is properly installed.
Vagrant uses the `VBoxManage` binary that ships with VirtualBox, and requires
this to be available on the PATH. If VirtualBox is installed, please find the
`VBoxManage` binary and add it to the PATH environmental variable.
```

### Explanation

This is caused by Vagrant using VirtualBox as a default provider in a context
where no libvirt info (e.g. from an existing box) is available.

### Fix

Run `export VAGRANT_DEFAULT_PROVIDER=libvirt` before using Pennyworth or
Vagrant.

## Permission Denied

### Message

```
/usr/lib64/ruby/gems/2.0.0/gems/fog-1.23.0/lib/fog/libvirt/requests/compute/vm_action.rb:7:in `create': Call to virDomainCreateWithFlags failed: internal error: process exited while connecting to monitor: char device redirected to /dev/pts/6 (label charserial0) (Libvirt::Error)
qemu-system-x86_64: -drive file=/var/lib/libvirt/images/mybox.qcow2,if=none,id=drive-virtio-disk0,format=qcow2: could not open disk image /var/lib/libvirt/images/mybox.qcow2: Permission denied

```

### Explanation

This is usually caused by wrong permissions of the `/var/lib/libvirt/images` directory or qemu being executed by a user without permissions to this directory.

### Fix

Check `/etc/libvirt/qemu.conf` to see which user is used to run qemu processes. Then either change the user in the file or change the ownership of `/var/lib/libvirt/images` to allow the user access.


## Unpackaging Failure

### Message

```
The box failed to unpackage properly. Please verify that the file you're
trying to add is not corrupted and try again. output from
attempting to unpackage (if any):
x ./
x ./Vagrantfile
x ./box.img: Write failed
x ./metadata.json
bsdtar: Error exit delayed from previous errors.
```

### Explanation

This is could be caused by a full hard disk, a corrupted box or a problem with remote directories.

### Fix

Depending on the cause of the problem:
- Clear up some space on your hard disk
- [Recreate the box you were trying to import](https://github.com/SUSE/pennyworth/wiki/Quick-Start#how-to-create-vargrant-boxes)
- Move your vagrant directory from remote to local disk by setting the environment variable `$VAGRANT_HOME` 
