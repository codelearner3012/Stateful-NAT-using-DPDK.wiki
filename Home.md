Welcome to the Stateful-NAT-using-DPDK wiki!

Stateful NAT Application 
A stateful NAT application replaces the source IP belonging to a private network to a public IP address which is then routed through the internet. In large scale application deployments over the cloud, a single application may span multiple data centers and need to rely on the routers available at the cloud service provider to route the packet through the network. Further, the application may have created an overlay network using a set of private IP addresses across the data centers requiring a customized NAT application to facilitate communication between the required areas. 

1. Design 
In source NAT the source IP address of the packet is changed to a configured pool of public IP addresses. Since the packets generated per second in a server scale application is quite high, the same IP address might make multiple requests for a public IP address to communicate on the internet. 
Stateful NAT maintains a mapping of the private IP address to the public IP address for a fixed time duration which usually lists between 20-60 seconds. Thus multiple public IP address requests from the same host are mapped to the previously allocated IP address. 
Multiple threads are used concurrently to read and write to/from these queues. On a multi-core system, each core can scan multiple receive queues and single transmit queues. The NAT mappings are shared across the cores. Such a scenario prevents the case where multiple packets with the same source IP arrive on different queues which are polled by different cores leading to the same address getting mapped to several public IP addresses. 
A Mapping lookup function scans through all the previous mappings and increments the packet count if a mapping for the incoming packet already exists. 
The mappings maintained are timed mappings that need to be deleted after a timeout in order to reclaim the public IP addresses and add them back to the pool to be reused by other incoming requests.
Since the NAT mapping structure is shared, locks are needed to keep the structure consistent but it should be fine-grained preventing a lock-step implementation. 
Once a public IP has been allocated, the packet is rewritten with the new IP address and is forwarded out of the outgoing port. Currently, only IP4 address translations are supported. 

2. Mapping delete 
Both the mapping create and mapping delete events would conflict with a simple scan to display the mappings or looking up an existing mapping. To prevent locking frequently, a delayed-delete mechanism is used.
A periodically running thread iterates through the list and marks all the timed out mappings in the mapping list for deletion. 
The deletion responsibilities are distributed at several locations. We aim at taking advantage of any iterations through the list that might take place and delete any TIMED_OUT mappings currently existing in the list. Currently, the list is iterated during a mapping lookup and a mapping display event. 
An additional cleanup task is scheduled to clear out the stalled mappings.

3. Implementation
The application was built in C on top of the existing l2fwd base-code. The base code includes the initialization of the packet buffers and the queues and the reading and writing of the received/sent packet m_buf onto the queues associated with the ports.  
The shared NAT mappings are implemented using a linked list of a struct that contains the current mapping information including the source IP, destination IP, nat IP, mapping creation timestamp, mapping state, etc. 
Since the deletion is delayed and a state field marks the timeout status for the current mapping, only the start timer is maintained and its difference with the current time indicates its remaining mapping duration. DPDK provides an API to read the value from the TSC register for the core to save the creation time of the packet. 
A mutex lock is used to exclusively iterate through the list and adding elements through the list. 
Two DPDK alarms are set which are provided by the EAL environment and are set to ring every configured amount of time after which it needs to be reset. 
One of the alarms is used to mark mappings that have timed out. No locks are acquired on the mappings at this time. 
The other alarm is used to periodically clean up timed mappings. A pthread_mutex_trylock is used to acquire access to the shared mapping list since other iterations might also be removing the mappings. 

4. Evaluation
The application was tested on Linux VM running on Vmware Fusion for MAC. 
The virtual machine was provisioned with three virtual network adapters and 2 processor cores. 
DPDK version 19.11.12 was used in the development of the application. 
To generate packets the scapy python tool was used. 
The application was launched on two logical cores with one port monitored core with a single Rx and Tx queues monitored by each core (This was the only configuration which distributed the incoming application receipt across both cores). Implemented two “show commands” which displays the current mappings and some packet statistics for debugging. A maximum configured pool size of 256 was configured and multiple packets were sent by scapy to observe the timing of the mappings.


