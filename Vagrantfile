require 'yaml'
vars = YAML.load_file('vars.yml')

Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.hostname = "gitops-pipeline"

  config.vm.network "private_network", ip: vars['vm_ip']

  # Disable the default synced folder to prevent NFS connection issues
  config.vm.synced_folder ".", "/vagrant", disabled: true 

  # KVM/QEMU specific
  config.vm.provider :libvirt do |libvirt|
    libvirt.memory = vars['vm_memory']
    libvirt.cpus = vars['vm_cpus']
  end

  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "setup.yml"
    ansible.become = true 
    # Note: Vagrant handles creating the Ansible inventory file automatically
  end
end