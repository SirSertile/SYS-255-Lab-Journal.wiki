# Testing Week 1 Requirements
1. xubuntu-wan trace to champlain.edu
   * ```tracepath -m 4 -b champlain.edu```
2. xubuntu-lan trace to champlain.edu
   * ```tracepath -m 5 -b champlain.edu```
   * The number of hops is increased to 5 as we have to pass the VyOS router
3. xubuntu-wan curling web01 
   * ```curl http://10.0.17.15```
4. xubuntu-wan sshing web01
   * ```ssh champuser@10.0.17.15```
# Testing Week 2 Requirements
1. curl eth0 on vyos1's IP from xubuntu-wan
   * ```curl http://10.0.17.15```
2. curl eth0 on vyos2's IP from xubuntu-wan
   * ```curl http://10.0.17.75```
3. curl eth0 on the virtual IP from xubuntu-wan
4. Examine arp table on xubuntu-wan and match MAC address to active VyOS eth0 gateway
5. SSH from xubuntu-wan to web01 using port forwarding through the virtual IP
6. Examine arp table on xubuntu-lan and match MAC address to active VyOS eth1 gateway
7. Bring down vyos1 to test redundancy and make sure the other gateway becomes active
8. Repeat 1-4 with one gateway down
9. xubuntu-lan trace to champlain.edu