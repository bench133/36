# 36
code8
from ipaddress import ip_network 
 
net = ip_network("122.159.136.144/255.255.255.248", strict=False) 
 
bin_addresses = [f"{address:b}" for address in net] 
 
counter = 0
for address in bin_addresses:
    if address.count("1") % 4 != 0: 
        counter += 1
 
print(counter)
