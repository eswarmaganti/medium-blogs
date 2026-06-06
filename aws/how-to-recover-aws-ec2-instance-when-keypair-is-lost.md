# Lost Your EC2 Key Pair? Here’s How to Recover Your Instance
> A step-by-step guide to restoring SSH access to an AWS EC2 instance when the key pair is lost.

## The Problem: Lost EC2 Key Pair
Imagine trying to SSH into your EC2 instance only to realize the private key is gone.

This is a situation many DevOps and Cloud engineers experience at least once. Losing the private key of an EC2 instance can happen easily, whether it’s in a development environment or even on a production server.

I personally encountered this situation when I accidentally deleted my private key and lost access to the instance. It can be a frustrating moment, especially when there is no direct way to retrieve the original key pair.

In this blog post, I’ll walk through a practical method to recover access to your EC2 instance when the SSH key pair is lost.


## What is an EC2 Key Pair and How Does It Work?

An EC2 key pair is a set of SSH keys used to securely access an EC2 instance. It consists of two components:

- *Public key* – Stored on the EC2 instance
- *Private key* – Downloaded and stored securely by the user

When launching an EC2 instance, AWS allows us to either create a new key pair or select an existing one. Key pairs can also be created separately from the EC2 console under `Network & Security → Key Pairs`.

An EC2 key pair works the same way as the SSH key pairs we typically generate using the ssh-keygen command on Linux systems.

When a key pair is associated with an EC2 instance during launch, AWS automatically places the public key into the instance's: `~/.ssh/authorized_keys` file during the instance's initial boot process. This is handled by the instance initialization scripts.

Later, when we connect to the instance using the `ssh` command and provide the private key, the SSH service on the server verifies it against the public key stored in the `authorized_keys` file.

If the keys match, the SSH authentication succeeds and we are granted access to the server.

This key-based authentication mechanism provides a secure way to access EC2 instances without relying on passwords.


## Why Losing the Private Key Is a Problem

The private key of an EC2 key pair is required to authenticate and access the instance using SSH. Since AWS only stores the public key on the server and never keeps a copy of the private key, losing the private key means there is no direct way to authenticate to the instance.

Unlike password-based authentication, key-based authentication depends entirely on the private key that matches the public key stored in the instance's authorized_keys file. If the private key is lost or accidentally deleted, SSH authentication will fail and you will no longer be able to log in to the server.

This situation can become especially problematic if the instance is running important applications or production workloads. Without SSH access, performing maintenance tasks, troubleshooting issues, or updating configurations becomes impossible.

Fortunately, even if the private key is lost, there are methods to recover access to the EC2 instance without rebuilding the server. In the next sections, we will walk through a practical recovery approach to regain access safely.

## The Recovery Methods 
We have two effective recovery methods to regain the access to the server.
- Recover Access by Mounting the EBS Volume to a New Instance
- Recover Access by Launching a New Instance from a Snapshot

### Mounting the EBS Volume to a New Instance
In this approach we will be detaching the root EBS volume of our server and attach the same to a new server which is launched using a new key-Pair.

1. Shutdown the server and Detach the root EBS Volume
2. Attach the root EBS Volume to a new server
3. Mount the EBS volume to a directory
4. Copy the new KeyPair PublicKey into the `.ssh/authorized_keys` file
5. Shutdown the server and unmount the root EBS Volume
6. Attach the root EBS Volume to the old server and start it

### Launching a new instance from a snapshot

1. Create a snapshot of the old server
2. Create an AMI from the snapshot
3. Launch a new Instance using the AMI with new Key-Pair