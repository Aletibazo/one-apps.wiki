[//]: # ( vim: set wrap : )

# Quick Start

Upon creation a VR is just a resource in OpenNebula, it doesn't perform any networking-related errands by itself, you must instantiate `Service Virtual Router` virtual machines to make anything happen. Here's a procedure to get you started:

1. Download the `Service Virtual Router`:

   ```shell
   $ onemarketapp export 'Service Virtual Router' vr1 --datastore default
   IMAGE
       ID: 0
   VMTEMPLATE
       ID: 0
   ```

2. Adjust the VM template to meet your needs:

   ```shell
   $ onetemplate update vr1
   ...
   ```

3. Create the VR:

   ```shell
   $ onevrouter create <<'EOF'
   NAME = "vr1"
   NIC = [
     NETWORK = "public",
     FLOATING_IP = "YES",
     FLOATING_ONLY = "YES" ]
   NIC = [
     NETWORK = "private",
     FLOATING_IP = "YES",
     FLOATING_ONLY = "NO" ]
   EOF
   ID: 0
   ```

4. Create VR instances:

   ```shell
   $ onevrouter instantiate vr1 vr1 --multiple 2
   ...
   ```
