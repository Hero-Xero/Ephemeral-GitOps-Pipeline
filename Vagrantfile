Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.hostname = "gitops-pipeline"

  config.vm.network "private_network", ip: "192.168.121.50"

  # Disable the default synced folder to prevent NFS connection issues
  config.vm.synced_folder ".", "/vagrant", disabled: true 

  # KVM/QEMU specific
  config.vm.provider :libvirt do |libvirt|
    libvirt.memory = 4096 
    libvirt.cpus = 2
  end

  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "setup.yml"
    ansible.become = true 
    # Note: Vagrant handles creating the Ansible inventory file automatically
  end
end