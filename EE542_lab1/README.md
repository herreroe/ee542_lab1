# EE542 Lab 1: VM Networking, Measurements, and Sockets

This repository contains my work for EE542 Laboratory 1. The lab used an Ubuntu client, an Ubuntu server, and a VyOS router in VMware.

## Part 1: Virtual Network Setup

I created two private LANs and connected them through VyOS:

- Ubuntu server: `192.168.10.100/24`
- VyOS server gateway: `192.168.10.1/24`
- Ubuntu client: `192.168.20.100/24`
- VyOS client gateway: `192.168.20.1/24`

The final network supported routing between the two LANs and internet access through source NAT.

## Part 2: Network Measurements

I used `ping`, `iperf3`, Linux traffic control, and SCP to study:

- Link rates of 10, 100, and 1000 Mbps
- Artificial delays from 0 to 500 ms
- Default and 2 MiB socket buffers
- TCP window sizes from 16 KiB to 305 KiB
- UDP and TCP throughput
- Packet loss from 0% to 10%
- SCP performance for a 200 MiB file

The results showed that TCP throughput decreased as RTT increased. Larger TCP windows and socket buffers helped in some cases, while packet loss caused the largest performance reduction.

## Part 3: TCP Socket Application

I wrote a TCP server and client in C. The server ran on the Ubuntu server and the client connected from the Ubuntu client through VyOS. The client sent a message, and the server returned the acknowledgment `I got your message`.

Compile the programs with:

```bash
gcc server.c -o server
gcc client.c -o client
```

Run the server:

```bash
./server 51718
```

Run the client from the other VM:

```bash
./client 192.168.10.100 51718
```

## Repository Contents

```text
report/
  EE542_Lab1_Writeup.docx

part2_measurements/
  EE542_Part2_Results.xlsx
  ee542_part2_measurements.tar.gz

part3_sockets/
  client.c
  server.c
  client_run.txt
  server_run.txt
```

## Author

Isabel Herrero Estrada
