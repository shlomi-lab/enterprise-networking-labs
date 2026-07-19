*router1*(1.1.1.1)
ena
conf t
ipv6 unicast-routing
int g0/0
ipv6 add 2000:0:0:A::3/64
no shut
exit
int g0/1
ipv6 add 2001:0:0:A::2/64
no shut
exit
int g0/2
ipv6 add 2001:0:0:B::2/64
no shut
end
wr
*router2*(2.2.2.2)
ena
conf t
ipv6 unicast-routing
int g0/0
ipv6 add 2001:0:0:A::1/64
no shut
exit
int g0/1
ipv6 add 2001:0:0:C::1/64
no shut
exit
int g0/2
ipv6 add 2000:0:0:B::3/64
no shut
end
wr
*router3*(3.3.3.3)
ena
conf t
ipv6 unicast-routing
int g0/0
ipv6 add 2001:0:0:C::2/64
no shut
exit
int g0/1
ipv6 add 2001:0:0:D::2/64
no shut
exit
int g0/2
ipv6 add 2000:0:0:D::3/64
no shut
end
wr
*router4*(4.4.4.4)
ena
conf t
ipv6 unicast-routing
int g0/0
ipv6 add 2001:0:0:D::1/64
no shut
exit
int g0/1
ipv6 add 2001:0:0:B::1/64
no shut
exit
int g0/2
ipv6 add 2000:0:0:C::3/64
no shut
end
wr
------------------------------
*router1*(1.1.1.1)
ena
conf t
ipv6 router eigrp 1377
no shut
eigrp router-id 1.1.1.1
exit
int g0/0
ipv6 eigrp 1377
int g0/1
ipv6 eigrp 1377
int g0/2
ipv6 eigrp 1377
end
wr
*router2*(2.2.2.2)
ena
conf t
ipv6 router eigrp 1377
no shut
eigrp router-id 2.2.2.2
exit
int g0/0
ipv6 eigrp 1377
int g0/1
ipv6 eigrp 1377
int g0/2
ipv6 eigrp 1377
end
wr
*router3*(3.3.3.3)
ena
conf t
ipv6 router eigrp 1377
no shut
eigrp router-id 3.3.3.3
exit
int g0/0
ipv6 eigrp 1377
int g0/1
ipv6 eigrp 1377
int g0/2
ipv6 eigrp 1377
end
wr
*router4*(4.4.4.4)
ena
conf t
ipv6 router eigrp 1377
no shut
eigrp router-id 4.4.4.4
exit
int g0/0
ipv6 eigrp 1377
int g0/1
ipv6 eigrp 1377
int g0/2
ipv6 eigrp 1377
end
wr


