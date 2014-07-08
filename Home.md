## Welcome to the Pennyworth wiki. 
<br>
**Pennyworth is a command line tool for easy setup and management of integration test environments using [Veewee](https://github.com/jedi4ever/veewee), [Vagrant](http://www.vagrantup.com/) and [KVM](http://www.linux-kvm.org /page/Main_Page).**
<br>
Installation instructions and basic usage is described in the [Pennyworth README](https://github.com/SUSE/pennyworth/blob/master/README.md)
<br>

## Example on how to use pennyworth with rspec
Given you have some project that does modify a file and you need to integration test this on a real system. You can use Pennyworth to simplify the creation and management of your test environment:

###Checkout pennyworth
`git co git@github.com:SUSE/pennyworth.git`

###Setup Pennyworth

###Build or import a vagrant box

###Write a rspec integration test using pennyworth to run inside the created box
Assuming you want to create some program that does create a file and writes something to it. You now first create an rspec test case that will take your (yet to be created) program, copy it into a defined vagrant box and execute it there. After that the content of the file it wrote inside the vm is compared to what is supposed to be written into it.

**Test case**<br>


**4. Write your functionality to make the test pass**
In our example it is sufficient to have a script called _create_a_file.sh_ with the following content:

`#!/bin/sh 
echo "Hello World" > /tmp/testfile`




