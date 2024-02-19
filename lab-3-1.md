My default gateway is 192.168.3.250, right?

useful code: in linux
ip route show.
arp -d.
ping.

in this lab we pinged our default gateway, our neighbors gateway, and google's DNS server's gateway to understand the ARP protocol. turns out googles was the default gateway. which means it never made it too google?