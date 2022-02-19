# Kubernetes stacked HA cluster on Hyper-V
In this deployment, we will be deploying a stacked architecture which means that the control plane nodes will have everything installed on each node:
- Kubernetes Control plane components
- etcd
- Load-Balancer components

The nodes will consist of three Alpine virt 3.13.5 standard installations. With the nodes up, Operating Systems installed and permanent network addresses given we need to consider one final step (due to the VIP), the network addressing for our cluster.
In our deployment we’ll manage this address scheme quite simply, with the first address for the VIP and all subsequent addresses following in parallel.
### References
[Easy internet access for Hyper-V guests using NAT](https://mytechiethoughts.com/windows/easy-internet-access-for-hyper-v-guests-using-nat/)
### Resources
| Type | Name | MAC | IP | Processors | Memory | Disk |
| :------------- | :----------: | :----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| Virtual NIC / Gateway | | |10.0.1.1/24||
| Virtual IP | k8s-cluster | |10.0.1.10/24||
| Master     | k8s-m01 | 02-15-5D-96-3E-01 | 10.0.1.11/24  | 2 | 2GB | 10GB |
| Master     | k8s-m02 | 02-15-5D-96-3E-02 | 10.0.1.12/24  | 2 | 2GB | 10GB |
| Master     | k8s-m03 | 02-15-5D-96-3E-03 | 10.0.1.13/24  | 2 | 2GB | 10GB |
| Worker     | k8s-w01 | 02-15-5D-96-3F-01 | 10.0.1.130/24 | 2 | 2GB | 10GB |
| Worker     | k8s-w02 | 02-15-5D-96-3F-02 | 10.0.1.131/24 | 2 | 2GB | 10GB |

### Hyper-V
#### Create the internal network switch
Create a simple internal switch. This switch connects to a virtual NIC in the system, so you don’t need any extra physical network cards or anything. Once this is done, any VMs connected to this switch will be able to talk to each other and can talk to the host machine, but not the host’s network or any other networks.
```
New-VMSwitch "NATNetworkKubernetesSwitch" -SwitchType Internal
```
#### Connect the vNIC to your vSwitch
The virtual internal switch connects to a virtual NIC. This virtual NIC is the upstream connection from your VMs via the switch you just created to your host machine. It’s easier to think of this as just giving your host machine an extra IP address. All traffic from/to the switch and the VMs behind the switch will use this virtual NIC and thus, it’s IP address. In other words, this virtual NIC is acting as a gateway.

Based on your planning, you should already know what network you’ll be creating so picking an IP address should be trivial. However, since this NIC is a gateway, convention dictates that you pick an address at one end of the network range. So something like x.x.x.1 or x.x.x.254. I like low numbers for my gateways and high numbers for my servers, but you can do whatever. Use the following PowerShell command to get things setup:
```
New-NetIPAddress -IPAddress 10.0.1.1 -PrefixLength 24 -InterfaceAlias "vEthernet (NATNetworkKubernetes)"
```
Just like before, you can use any name you want for the -InterfaceAlias but it should relate to your network name in some way. In addition, it’s convention that you label it ‘vEthernet’ so you can easily tell which NICs are real and which ones are linked to Hyper-V. Whatever you name it, that’s what will show up in your ‘Network Connections’ control panel applet and in ‘ipconfig’ reports, so pick something that makes sense!

When we make the virtual switch, a new vNIC is automatically created and named for us. To see what’s happening and understand this cryptic error message, run the following command after you get that error message:
```
Get-NetAdapter
```
Look for a Hyper-V Virtual Ethernet Adapter having a name starting with vEthernet and containing your switch name. Because this is already created, Windows is looking for this name as the InterfaceAlias in the command above. However, this name is messy and ugly so we are going to fix that now.
```
# see information in 'list' view so things aren't truncated
Get-NetAdapter -InterfaceDescription 'Hyper-V*' | fl

# rename things the way you want
Rename-NetAdapter -Name "vEthernet (ulgy switch-based name)" -NewName "vEthernet (better name)"
```
For example, your command might look like:
```
Rename-NetAdapter -Name "vEthernet (vSwitch (NATNetwork))" -NewName "vEthernet (NATNetworkKubernetes)"
```
Now that we’ve cleaned that up and the names look better, you can run the previous command properly without Powershell complaining:
```
New-NetIPAddress -IPAddress 10.0.1.1 -PrefixLength 24 -InterfaceAlias "vEthernet (NATNetworkKubernetes)"
```
#### Setup NAT
Create a NAT mapping from your virtual network’s private address range to your host’s physical NIC IP address.
```
New-NetNAT -Name "NATNetworkKubernetes" -InternalIPInterfaceAddressPrefix 10.0.1.0/24
```
you can choose anything for the -Name parameter but, it should be your previously decided upon network name so that your vSwitch, vNIC and vNetwork all relate to each other. It should go without saying that your vNIC address must be within the address range you select here for -InternalIPInterfaceAddressPrefix otherwise how would it function as the gateway for your machines
#### Create and configure Virtual Machines
Creation
- Especificar el nombre y la ubicación > Nombre: <nombre vm>
- Especificar generación > Generación 2
- Asignar memoria > Memoria de inicio: 2048
- Asignar memoria > No usar la memoria dinámica para esta máquina virtual
- Confirurar funciones de red > Conexión > Virtual switch NATNetworkKubernetesSwitch
- Conectar disco duro virtual > Tamaño: 10 GB
- Opciones de inslación > Instalar un SO desde un archivo de imagen de arranque: alpine-virt-3.12.0-x86_64.iso

Settings
- Firmware: Boot order hard drive first
- Seguridad: Not enable secure boot
- Seguridad: Enable Trusted Platform Module
- Procesador: 2 processors
- Adaptador de red > Caracteristicas avanzadas: Static MAC address
- Servicios de integración
-- No sincronización de hora
-- Sí servicios invitados
- Puntos de control: No habilitar puntos de control
- Acción de inicio automática: Nada
- Acción de detemción automática: Apagar el sistema operativo invitado
#### Install OS
root
setup-alpine
es
es
<hostname>
<ip address>
netmask 255.255.255.0
gateway 10.0.1.1
DNS domain name softimes.com
DNS namesservers 8.8.8.8 8.8.4.4
root password
timezone Europe/Madrid
HTTP proxy URL none
NTP chrony
mirror number: 1
ssh server openssh
disk: sda
use as: lvm
use as: sys
erase disk: y
reboot
vi /etc/ssh/sshd_config
PermitRootLogin yes
service sshd restart
Desde máquina host:
cd .ssh
ssh-keygen
ssh-copy-id root@ip
ssh -i <key> root@ip
vi /etc/ssh/sshd_config
PermitRootLogin prohibit-password
service sshd restart
mv /etc/profile.d/color_prompt /etc/profile.d/color_prompt.sh
exit
	ssh -i <key> root@ip
	vi /etc/apk/repositories


```
Hola
```

