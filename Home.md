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
`rspec simple.spec 
FWrite Hello World to file works flawlessly                            : 41.899055237
  Boot machine 'sles12'                                               : 41.032015306
  Other                                                               : 0.8670399310000008


Failures:

  1) Write Hello World to file works flawlessly
     Failure/Error: vm.inject_file("./create_a_file.sh", "/tmp")
     ExecutionFailed:
       Execution of "scp -o UserKnownHostsFile\=/dev/null -o StrictHostKeyChecking\=no ./create_a_file.sh root@192.168.122.71:/tmp" failed with status 1: Warning: Permanently added '192.168.122.71' (ECDSA) to the list of known h (...).
       Standard output:
        
       
       Error output:
        Warning: Permanently added '192.168.122.71' (ECDSA) to the list of known hosts.
       ./create_a_file.sh: No such file or directory
     # /usr/src/alfred/pennyworth/lib/vm.rb:71:in `rescue in inject_file'
     # /usr/src/alfred/pennyworth/lib/vm.rb:58:in `inject_file'
     # ./simple.spec:10:in `block (2 levels) in <top (required)>'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:72:in `block (3 levels) in <top (required)>'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:29:in `call'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:29:in `block in measure'
     # /usr/lib64/ruby/2.0.0/benchmark.rb:281:in `measure'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:28:in `measure'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:71:in `block (2 levels) in <top (required)>'

Finished in 48.13 seconds (files took 0.2221 seconds to load)
1 example, 1 failure

Failed examples:

rspec ./simple.spec:4 # Write Hello World to file works flawlessly`

###Write code to make the test pass
In our example it is sufficient to have a script called _create_a_file.sh_ with the following content:

    #!/bin/sh 
    echo "Hello World" > /tmp/testfile


```

rspec simple.spec 
FWrite Hello World to file works flawlessly                            : 41.899055237
  Boot machine 'sles12'                                               : 41.032015306
  Other                                                               : 0.8670399310000008
 
 
Failures:
 
  1) Write Hello World to file works flawlessly
     Failure/Error: vm.inject_file("./create_a_file.sh", "/tmp")
     ExecutionFailed:
       Execution of "scp -o UserKnownHostsFile\=/dev/null -o StrictHostKeyChecking\=no ./create_a_file.sh root@192.168.122.71:/tmp" failed with status 1: Warning: Permanently added '192.168.122.71' (ECDSA) to the list of known h (...).
       Standard output:
 
 
       Error output:
        Warning: Permanently added '192.168.122.71' (ECDSA) to the list of known hosts.
       ./create_a_file.sh: No such file or directory
     # /usr/src/alfred/pennyworth/lib/vm.rb:71:in `rescue in inject_file'
     # /usr/src/alfred/pennyworth/lib/vm.rb:58:in `inject_file'
     # ./simple.spec:10:in `block (2 levels) in <top (required)>'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:72:in `block (3 levels) in <top (required)>'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:29:in `call'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:29:in `block in measure'
     # /usr/lib64/ruby/2.0.0/benchmark.rb:281:in `measure'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:28:in `measure'
     # /usr/src/alfred/pennyworth/lib/spec_profiler.rb:71:in `block (2 levels) in <top (required)>'
 
Finished in 48.13 seconds (files took 0.2221 seconds to load)
1 example, 1 failure
 
Failed examples:
 
rspec ./simple.spec:4 # Write Hello World to file works flawlessly



```