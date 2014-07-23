# How to create vagrant boxes

###Create a veewee template

You can build vagrant boxes in different ways, for pennyworth however at the moment only veewee is supported as an image build helper.

In order to build a base image a veewee definition that instructs veewee on how the image is supposed to look like and how it is going to be installed, is required. 

Fortunately there are already a number of existing veewee definitions available as templates which you can customize according to your needs. A detailed explanation on how to get and modify them can be found in the [Veewee documentation](https://github.com/jedi4ever/veewee/blob/master/doc/basics.md).

The basic steps to get a vagrant base box up and running are:

**Go to the pennyworth directory and create a veewee directory**

```bash
$> cd pennyworth/
$> mkdir veewee
$> cd veewee/
```

**List definition templates**

```bash
$> bundle exec veewee kvm templates
```

You should see a list of available templates.

**Create your own box definition based on a template**

e.g. for Ubuntu:  

```bash
$> bundle exec veewee kvm define 'mybox' 'ubuntu-13.10-server-amd64'
```

**Edit the definition and adjust it to your needs**

You will find the definition file at<br> 
_pennyworth/veewee/definitions/mybox/_.<br>
For details on how to edit it please visit the [Veewee documentation](https://github.com/jedi4ever/veewee/blob/master/doc/customize.md).<br>
In addition to the definition file there will be other installation method related files in the definitions directory. They differ between operating systems and can also be adjusted to your needs like adding packages or creating a custom partitioning. Please use the corresponding documentation for the respective installation method for details on how to modify the installer settings.

**Let pennyworth know about your newly defined box**

Now you need to tell Pennyworth what it is supposed to build by adding your boxname to pennyworth/config/setup.yml. Under the section 'base images' write the name of your defined boxes that you want to built:

```
...
 base_images:
   - mybox
...
```

**Build your box through Pennyworth**

Now you are ready to start the image build. Be aware that the exact installation process is dependent on the template / operating system you choose.

Once the installation is running, you can monitor its progress by connecting to the installer with vncviewer. Depending on the number of already running kvm guests on your system the port might differ. If you only run the veewee box build you usually get access to it with

```vncviewer :0```

Start the image build with

```bash
$> pennyworth build-base --definitions-dir=pennyworth/
```

This will produce output like
```
Creating base images...

--- mybox ---
  Building base image...
  Validating base image...
  Exporting image as box for vagrant...
```

You can also watch the pennyworth log at /tmp/pennyworth.log at this time.<br>
Be advised that many automated installers require installation config file(s) to be provided via a webserver. This is handled by veewee just fine, as long as you have port 80 opened between your local system and the virtual network card in the VM.


**Import your locally built image into Pennyworth**

Once the build succeeded you will have a base box image at _pennyworth/veewee/mybox.box_ which you can now import into Pennyworth:

```bash
$> pennyworth import-base --local --definitions-dir=pennyworth/
```


**Create an entry in the Vagrantfile for systems based on the box**

Your just imported base box can now be used to create a test environment consisting of one or more VMs. They are defined in _pennyworth/vagrant/Vagrantfile_. For details on the syntax and keywords available please visit the [Vagrant documentation](http://docs.vagrantup.com/v2/vagrantfile/index.html).

A simple entry for creating a test environment with one virtual machine could look like this:
```
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  config.vm.define :ubuntu_vm do |ubuntu|
    ubuntu.vm.box = "mybox"

  ubuntu.vm.provider :libvirt do |domain|
    domain.memory = 1024
      domain.cpus = 1
      domain.nested = false
      domain.volume_cache = 'none'
    end
  end
end
```

**List all configs, boxes and VMs managed by Pennyworth**

You can now check if everything is setup correctly with ```$> pennyworth list```, which will show you everything pennyworth manages:
```bash
$> pennyworth list
Vagrant box definitions managed by pennyworth:
  mybox

Downloaded distribution ISOs:
  ubuntu-13.10-server-amd64.iso

Available Vagrant boxes:
  mybox                      (libvirt)

Availabe VMs:
  ubuntu_vm
```

**Boot the image using Pennyworth to verify everything works as expected**

Now everything should be in place and you can do a final check to see if the test VM works by simply booting it up with pennyworth:

```bash
$> pennyworth up ubuntu_vm
```

This will start your VM and on which you can either login via ssh or access its desktop via vncviewer. Once this is working, you can use your setup to create integration tests with rspec that can be executed inside your VM(s). If you experience issues while trying to create a box please visit our [Troubleshooting page](https://github.com/SUSE/pennyworth/wiki/Troubleshooting).

# How to setup a virtual test environment

## How to use pennyworth with rspec

Given that you have some project which modifies a file and you need to integration test this on a real system, you can use Pennyworth to simplify the creation and management of your test environment.

### Write a rspec integration test using pennyworth to run inside a vagrant box

Assuming you want to create a program that creates a file and writes something to it. You now first create an rspec test case that will take your (yet to be created) program, copy it into a defined vagrant box and execute it there. After that the content of the file inside the vm is compared to the expected content.

**Test case**

```ruby
# Require the spec.rb from pennyworth. Adjust the path to where you checked out pennyworth from git.
require_relative "../pennyworth/lib/spec"
    
describe "Write Hello World to file" do
  it "works flawlessly" do

    # Start the previously create vagrant VM - ubuntu_vm. You can see all your existing boxes using _pennyworth list_ on the command line.
    vm = start_system(box: "ubuntu_vm")

    # Copy the file to be tested to /tmp inside the booted box and execute it.
    vm.inject_file("./create_a_file.sh", "/tmp")
    vm.run_command("/tmp/create_a_file.sh", as: "vagrant")

    # Retrieve the actual output from the file written by the tested file.
    actual = vm.run_command(
      "cat /tmp/testfile",
      stdout: :capture,
      as: "vagrant"
    )

    # Compare the expected value with what was actually written to file.
    expected = "Hello World\n"
    expect(actual).to eq(expected)

    # Shutdown the vagrant box.
    vm.stop
  end
end
```

Save the code to mytest.rb.

### Run the test and see it fail

```
rspec mytest.spec 
Write Hello World to file works flawlessly                            : 41.822297319
  Boot machine 'ubuntu_vm'                                               : 40.943038626
  Other                                                               : 0.879258692999997


Failures:

  1) Write Hello World to file works flawlessly
     Failure/Error: vm.inject_file("./create_a_file.sh", "/tmp")
     ExecutionFailed:
       Execution of "scp -o UserKnownHostsFile\=/dev/null -o StrictHostKeyChecking\=no ./create_a_file.sh root@192.168.122.155:/tmp" failed with status 1: Warning: Permanently added '192.168.122.155' (ECDSA) to the list of known (...).
       Standard output:
        
       
       Error output:
        Warning: Permanently added '192.168.122.155' (ECDSA) to the list of known hosts.
       ./create_a_file.sh: No such file or directory
     # /usr/src/foo/pennyworth/lib/vm.rb:71:in `rescue in inject_file'
     # /usr/src/foo/pennyworth/lib/vm.rb:58:in `inject_file'
     # ./mytest.spec:10:in `block (2 levels) in <top (required)>'
     # /usr/src/foo/pennyworth/lib/spec_profiler.rb:72:in `block (3 levels) in <top (required)>'
     # /usr/src/foo/pennyworth/lib/spec_profiler.rb:29:in `call'
     # /usr/src/foo/pennyworth/lib/spec_profiler.rb:29:in `block in measure'
     # /usr/lib64/ruby/2.0.0/benchmark.rb:281:in `measure'
     # /usr/src/foo/pennyworth/lib/spec_profiler.rb:28:in `measure'
     # /usr/src/foo/pennyworth/lib/spec_profiler.rb:71:in `block (2 levels) in <top (required)>'

Finished in 48.04 seconds (files took 0.21369 seconds to load)
1 example, 1 failure

Failed examples:

rspec ./mytest.spec:4 # Write Hello World to file works flawlessly
```

### Write code to make the test pass

In our example it's sufficient to have a script called _create_a_file.sh_ with the following content:

```bash
#!/bin/sh 
echo "Hello World" > /tmp/testfile
````

### Rerun the test and watch it pass

```
rspec mytest.spec 
.Write Hello World to file works flawlessly                            : 49.04209236
  Boot machine 'ubuntu_vm'                                               : 42.282133311
  Other                                                               : 6.7599590489999954


Finished in 51.12 seconds (files took 0.21129 seconds to load)
1 example, 0 failures
```
