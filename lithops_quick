# Quick Start

After downloading the appliance from Marketplace, follow this steps to have a basic Lithops instance with localhost compute and storage backends.

Steps to deploy a Lithops instance:
1. Download the Lithops appliance from the OpenNebula Community Marketplace. This will download the VM template and the image for the OS.
   ```
   $ onemarketapp export 'Service Lithops' Lithops --datastore default
   ```

2. Adjust the VM template as desired (i.e. CPU, MEMORY, number of disks). It should look similar to this:
   ```

   ```
3. Instantiate Lithops template:
   ```
   $ onetemplate instantiate Lithops
   ```
   This will prompt the user for the contextualization parameters, set the defaults for localhost compute.
4. Attach a new NIC to the VM:
   ```
   $ onevm nic-atttach VM_ID --network VNET_ID
   ```
5. Access your new Lithops instance and check Lithops is working:
   ```
   $ onevm ssh VM_ID

   root@localhost:~# lithops hello
   ```

Next: [Lithops Features and usage](lithops_feature)
