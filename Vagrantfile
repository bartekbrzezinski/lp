# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

  config.vm.box = "boxen/ubuntu-24.04"
  config.vm.box_version = "2025.08.20.12"

  config.vm.synced_folder "/mnt/c/Users/bebe/vagrant", "/vagrant"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "4096"
    # Setting cpus breaks VBox, we will never know why
    # vb.cpus = 2
  end

  config.vm.provision :ansible do |ansible|
    ansible.verbose = "v"
    ansible.playbook = "provisioning/playbook.yaml"
  end

end
