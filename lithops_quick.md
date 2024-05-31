# Quick Start

After downloading the appliance from Marketplace, follow this steps to have a basic Lithops instance with localhost compute and storage backends.

Steps to deploy a Lithops instance:
1. Download the Lithops appliance from the OpenNebula Community Marketplace. This will download the VM template and the image for the OS.
   ```
   $ onemarketapp export 'Service Lithops' Lithops --datastore default
   ```

2. Adjust the VM template as desired (i.e. CPU, MEMORY, number of disks). It should look similar to this:
   ```
   CONTEXT = [
      NETWORK = "YES",
      ONEAPP_BACKEND = "$ONEAPP_BACKEND",
      ONEAPP_MINIO_ACCESS_KEY_ID = "$ONEAPP_MINIO_ACCESS_KEY_ID",
      ONEAPP_MINIO_BUCKETT = "$ONEAPP_MINIO_BUCKETT",
      ONEAPP_MINIO_ENDPOINT = "$ONEAPP_MINIO_ENDPOINT",
      ONEAPP_MINIO_SECRET_ACCESS_KEY = "$ONEAPP_MINIO_SECRET_ACCESS_KEY",
      ONEAPP_STORAGE = "$ONEAPP_STORAGE",
      ONE_APP_MINIO_ENDPOINT_CERT = "$ONE_APP_MINIO_ENDPOINT_CERT",
      SSH_PUBLIC_KEY = "$USER[SSH_PUBLIC_KEY]" ]
   CPU = "1"
   DISK = [
      IMAGE = "service-Lithops",
      IMAGE_UNAME = "oneadmin" ]
   GRAPHICS = [
      LISTEN = "0.0.0.0",
      TYPE = "VNC" ]
   HOT_RESIZE = [
      CPU_HOT_ADD_ENABLED = "NO",
      MEMORY_HOT_ADD_ENABLED = "NO" ]
   HYPERVISOR = "kvm"
   LOGO = "images/logos/ubuntu.png"
   MEMORY = "2048"
   MEMORY_UNIT_COST = "MB"
   USER_INPUTS = [
      ONEAPP_BACKEND = "O|text|Compute backend| |localhost",
      ONEAPP_MINIO_ACCESS_KEY_ID = "O|text|MinIO account user access key| |",
      ONEAPP_MINIO_BUCKETT = "O|text|MinIO bucket name| |",
      ONEAPP_MINIO_ENDPOINT = "O|text|MinIO endpoint URL| |",
      ONEAPP_MINIO_SECRET_ACCESS_KEY = "O|text|MinIO account user secret access key| |",
      ONEAPP_STORAGE = "O|text|Storage backend| |localhost",
      ONE_APP_MINIO_ENDPOINT_CERT = "O|text64|CA certificate for MinIO connection| |" ]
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
