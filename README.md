# Networking-Notes

## Subnetting and SuperNetting

it is the process of handling network where Subnetting is the process of dividing the bigger Network into Smaller Networks and SuperNetting is the process of combining small Networks into a bigger Network. <br>
It uses the concept of Octect rule. There are 4 octect in a Network Address. Basic Subnet Mask is 255.255.255.255 . <br>
Now we have a concept of CIDR (Classless inter-domain Routing. It has three Classes. <br>
Class A where first 8 bits or first octect is reserved for Network and rest are given to the host. <br>
Class B where first 16 bits are reserved for Network and rest are for the Hosts. <br>
Class C where first 24 bits are reserved for Network and rest are for the Hosts. <br>
To Calculate the  number of Ip available we use the concept of (2 to the power of bits left for hosts - 2) . For Example if 2 bits are reserved for host then the Available IPS are 2^2 -2 = 4-2 = 2. So we will have 2 IP which we can use effectively. <br>
We can perform a simple experiment with the docker network to see and use the available IPS.<br>
we have to run the following commands <br>
docker network create --subnet 192.168.10.0/29 practice-net. <br>
docker network inspect practice net <br>
for i in {1..7}; do  docker run -d --name container-$i --network practice network alpine sleep 1000 <br>
done <br>
