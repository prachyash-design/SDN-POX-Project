# SDN Mininet Project (POX Controller)

## Problem Statement
This project demonstrates SDN using Mininet and POX controller.
It implements forwarding and blocking logic and analyzes bandwidth using iperf.

## Tools Used
- Mininet
- POX Controller
- iperf

## Topology
Simple topology with 2 hosts and 1 switch.

## How to Run

### Step 1: Run POX Controller
cd ~/pox
./pox.py my_controller

### Step 2: Run Mininet
sudo mn --controller=remote

## Test Cases

### 1. Normal Communication
pingall → success

### 2. Blocking Scenario
Traffic from h1 to h2 is blocked

## Bandwidth Test
iperf results show throughput between hosts

## Results
(Screenshots attached in results folder)

## Conclusion
SDN allows dynamic control of traffic using controller logic.
