## Welcome to the Pennyworth wiki. 
<br>
**Pennyworth is a command line tool for easy setup and management of integration test environments using [Veewee](https://github.com/jedi4ever/veewee), [Vagrant](http://www.vagrantup.com/) and [KVM](http://www.linux-kvm.org /page/Main_Page).**
<br>
Installation instructions and basic usage is described in the [Pennyworth README](https://github.com/SUSE/pennyworth/blob/master/README.md)
<br>

## Example on how to use pennyworth with rspec
Given you have some project that does modify a file and you need to integration test this on a real system. You can use Pennyworth to simplify the creation and management of your test environment.

###Write a rspec integration test using pennyworth to run inside a vagrant box
Assuming you want to create some program that does create a file and writes something to it. You now first create an rspec test case that will take your (yet to be created) program, copy it into a defined vagrant box and execute it there. After that the content of the file it wrote inside the vm is compared to what is supposed to be written into it.

**Test case**<br>

Require the spec.rb from pennyworth. Adjust the path to where you checked out pennyworth from git.

    require_relative "../pennyworth/lib/spec"
    
    describe "Write Hello World to file" do
      it "works flawlessly" do

Start the previously create vagrant box, here called mybox. You can see all your existing boxes using `pennyworth list` on the command line.

        vm = start_system(box: "mybox")

Copy the file to be tested to /tmp inside the booted box and execute it.

        vm.inject_file("./create_a_file.sh", "/tmp")
        vm.run_command("/tmp/create_a_file.sh", as: "vagrant")

Retrieve the actual output from the file written by the tested file.

        actual = vm.run_command(
          "cat /tmp/testfile",
          stdout: :capture,
          as: "vagrant"
        )

Compare the expected value with what was actually written to file.

        expected = "Hello World\n"
        expect(actual).to eq(expected)

Shutdown the vagrant box.

        vm.stop
      end
    end

Save the code to mytest.rb.

###Run the test and see it fail

Run it

`rspec ./mytest.rb`

See the test fail


----

----

###Write code to make the test pass
In our example it is sufficient to have a script called _create_a_file.sh_ with the following content:

    #!/bin/sh 
    echo "Hello World" > /tmp/testfile






