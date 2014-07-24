This page provides a basic FAQ about what happens in the background when Pennyworth is executed.
* [pennyworth build-base](#pennyworth-build-base)
  - [Where is the `<image definition>`?](#where-is-the-image-definition)
  - [It downloads an .iso image - where does that get stored?](#it-downloads-an-iso-image---where-does-that-get-stored)
  - [Where is the image file located during the installation?](#where-is-the-image-file-located-during-the-installation)
  - [When the image gets exported as vagrant box, where does it go?](#when-the-image-gets-exported-as-vagrant-box-where-does-it-go)
  - [When the image gets imported to vagrant, where does it go?](#when-the-image-gets-imported-to-vagrant-where-does-it-go)
  - [Why does the build fail when trying to access hosts on the Internet?](#why-does-the-build-fail-when-trying-to-access-hosts-on-the-internet)
* [pennyworth up](#pennyworth-up)
  - [How does pennyworth know which box to use?](#how-does-pennyworth-know-which-box-to-use)
  - [What happens if i start a system using pennyworth up for the first time?](#what-happens-if-i-start-a-system-using-pennyworth-up-for-the-first-time)

### pennyworth build-base

#### Where is the `<image definition>`?

The description consists of files located in
 `pennyworth/veewee/definitions/<image definition>`
(e.g. `pennyworth/veewee/definitions/base_opensuse13.1_kvm`)


#### It downloads an .iso image - where does that get stored?

The iso image gets downloaded to `/tmp/open-uri<xxxxxxxx-xxxx-xxxxxx>` and once downloaded completely its md5 sum is checked and it then gets moved to `pennyworth/veewee/iso/<iso_name_on_server>`


#### Where is the image file located during the installation?

In `/var/lib/libvirt/images/<image_definition_name>.qcow2`
(E.g. `/var/lib/libvirt/images/base_opensuse13.1_kvm.qcow2`)


#### When the image gets exported as vagrant box, where does it go?

To `pennyworth/veewee/<image_definition_name>.box`


#### When the image gets imported to vagrant, where does it go?

To `~/.vagrant.d/boxes/<image definition>/libvirt/box.img`


#### Why does the build fail when trying to access hosts on the Internet?

When building the box some external resources need to be accessible, e.g.
the RubyGems server for installing gems or GitHub for getting the Pennyworth
source code. Access to these hosts fails with some error logged in the
pennyworth log file, when IP forwarding is not enabled on the host machine. This
can be done following the instructions on the [libvirt
Wiki](http://wiki.libvirt.org/page/Guest_can_reach_host,_but_can't_reach_outside_network):

    sysctl -w net.ipv4.ip_forward=1
    service libvirtd restart


### pennyworth up

#### How does pennyworth know which box to use?

The Vagrantfile contains an entry that defines the system name and which box to use.

E.g.:

```ruby
config.vm.define :pennyworth do |pennyworth|
  pennyworth.vm.box = "base_opensuse13.1_kvm"
end
```


#### What happens if i start a system using pennyworth up for the first time?

* Vagrant creates a libvirt domain for the system, called `vagrant_XXXXXXXXXX`
* Next it uploads the base box from `~/.vagrant.d/boxes/<image definition>/libvirt/box.img` to the libvirt `default` storage pool at `/var/lib/libvirt/images/`. The image file is called `<image definition>_vagrant_box_image.img`. E.g. `/var/lib/libvirt/images/base_opensuse13.1_kvm_vagrant_box_image.img`
* Now the domain gets a qcow2 image called `vagrant_XXXXXXXXXX.img` defined which is using `/var/lib/libvirt/image/<image definition>_vagrant_box_image.img` as backing file.
* The libvirt domain id gets stored at `pennyworth/vagrant/.vagrant/machines/<system>/libvirt/id` E.g. `pennyworth/vagrant/.vagrant/machines/master/libvirt/id`

Here a picture of how the domain and its images are setup:
![Vagrant system disk layout](images/vagrant-system-disk-layout.png)