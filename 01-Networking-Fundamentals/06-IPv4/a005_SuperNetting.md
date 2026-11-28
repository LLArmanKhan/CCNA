# Supernetting

## 1. Introduction to Supernetting

Supernetting is the opposite of Subnetting.

- **Subnetting:** In subnetting, we logically divide one large network into multiple smaller networks.
- **Supernetting:** In supernetting, we logically combine multiple smaller networks into one larger network.

### Definition

Supernetting is the process of combining two or more IP networks into a single larger network using a common, shorter network prefix (CIDR value).

For basic supernetting, we combine networks that have the same subnet mask or CIDR value.

### Why Do We Use Supernetting?

Supernetting reduces the number of entries in a router's routing table. Instead of maintaining multiple entries for different networks, we combine them into a single supernetted entry.

## 2. Conditions for Supernetting

There are three important conditions that must be satisfied to perform basic supernetting:

### A. Networks Should Be Contiguous in Nature

The IP networks that we are combining must be continuous, meaning their IP address ranges should be consecutive.

### B. All IP Networks Should Have the Same Size

The networks that we are combining must have the same address block size.

For example, if one network has 64 IP addresses, the other network should also have 64 IP addresses.

### C. Network ID Should Be Properly Aligned

The starting Network ID must be divisible by the total number of IP addresses in the combined network block.

This ensures that the supernetted network starts at a valid network boundary.

## 3. Why Do We Need Supernetting?

Let's understand the requirement of supernetting with an example.

![alt text](b0017_image.png)

Consider that we have a centralized router, R1, which is connected to four other routers: R2, R3, R4 and R5.

Each of these routers has multiple networks connected to it.

Now, suppose traffic arrives at R1. R1 needs to decide where to forward that traffic, whether to R2, R3, R4 or R5.

For this purpose, R1 maintains a routing table containing information about destination networks and their corresponding interfaces.

However, if R2 has multiple networks connected to it, R1 needs to maintain multiple routing table entries for those networks.

We want to avoid maintaining multiple entries for the networks connected to the same router.

### Solution: Supernetting

What we do is combine the different networks connected to R2 into a single larger network using supernetting.

We then update R1's routing table with this single supernetted network entry.

Now, whenever a packet arrives at R1 with a destination belonging to this supernetted network, R1 knows that it needs to forward the traffic towards R2.

R2 will then forward the traffic to the required destination network.

Therefore, instead of maintaining multiple entries for the networks connected to R2, R1 maintains only one entry for their supernetted network.

### Advantages of Supernetting

- Reduces the number of routing table entries.
- Reduces routing table complexity.
- Reduces the amount of routing information that routers need to maintain.
- Makes the overall routing system more efficient.

## 4. How Does Supernetting Work?

Let's understand the working of supernetting with a simple example.

![alt text](b0018_image.png)

Suppose we have two routers, R1 and R2, connected to each other.

Router R2 has two different networks:

- Network 1 (N1)
- Network 2 (N2)

Now, a packet arrives at R1, and R1 needs to decide whether to forward the packet towards R2 or another network.

Since R2 has two different networks, we combine N1 and N2 into a single larger network using supernetting.

We then maintain the supernetted network entry in R1's routing table.

Now, R1 knows that whenever a packet arrives for this supernetted network, it needs to forward that traffic towards R2.

Router R2 will then forward the packet to the required destination network.

This is how supernetting helps reduce routing table entries.

## 5. Performing Supernetting (Practical Example)

![alt text](b0019_image.png)

![alt text](b0020_image.png)

## 6. Routing Table: Before and After Supernetting

Let's understand how supernetting reduces routing table entries.

### A. Without Supernetting

Router R1 maintains two separate entries for the two networks.

| Destination | Subnet Mask | Interface | Metric |
|---|---|---|---|
| 198.10.20.0 | 255.255.255.0 | 0/0 | X |
| 198.10.21.0 | 255.255.255.0 | 0/0 | X |

Here, R1 maintains two different routing table entries.

### B. With Supernetting

After performing supernetting, both networks are combined into a single network.

| Destination | Subnet Mask | Interface | Metric |
|---|---|---|---|
| 198.10.20.0 | 255.255.254.0 | 0/0 | X |

Now, R1 maintains only one routing table entry instead of two.

This is how supernetting reduces the number of entries in a router's routing table.

## 7. Final Summary

1. Supernetting is the opposite of subnetting.
2. It combines two or more smaller networks into one larger network.
3. For basic supernetting, networks should have the same subnet mask or CIDR value.
4. Networks must be contiguous in nature.
5. All networks must have the same address block size.
6. The starting Network ID must be properly aligned with the combined block size.
7. Supernetting reduces the number of entries in a router's routing table.
8. To perform supernetting:
   - Convert the Network IDs into binary.
   - Perform the AND operation to obtain the common network address in this example.

  ---

## 8. References

**Video:** Supernetting in Hindi/Urdu | What is Supernetting | How to do Supernetting | CCNA Full course

**Channel:** Technical Guftugu

**Link:** https://youtu.be/x3ffllGPgSg?si=mTbVMsOdIqIoxaWq
   - Find the first different bit from MSB towards LSB.
   - Calculate the new CIDR value using the common leading bits.

### Example Result

`198.10.20.0/23`
