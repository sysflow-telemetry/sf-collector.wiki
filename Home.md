# Notes on Branches:

## bpf_mods
1. changes the base image from rhel to centos.
2. dials back llvm to 9.0 to support ebpf.
3. fixes ebpf.

## opt-upgrade-sysdig-0.27

1. Modifies the sysdig probe to remove system calls we don't use. 
2. enables ebpf support
3. upgrades to 0.27.0