---
title: Talos Upgrade
date: 2026-11-26
categories: [Homelab, Kubernetes]
tags: [talos, kubernetes]
---
Last weekend I upgraded Talos from version 1.13 to 1.14. Kubernetes has to be upgraded separately, so I did that as well. 
It was my first time doing this on Talos, and overall, everything went pretty smoothly and without any problems. 

For the Talos upgrade you just have to get the new image version for your specific configuration from the Talos-Factory page 
and run 'talosctl upgrade' command with your new image.
Really impressive was how convenient the Kubernetes upgrade on Talos works:
You just run the 'talosctl upgrade-k8s' command with the version number you want to upgrade to and with the IP of one control-plane node. 
From there everything runs automatically - for all nodes in your cluster!

But as always with new things, there was something to struggle with.
With Talos version 1.14 the format of the machine config (controlplane.yaml) had a lot of changes 
and is now mostly organized as single dedicated configuration documents. 
The old style still would work but is deprecated now. So I wanted to adjust my machine config to the new format.

When I had set up my Talos node, I had to configure some specific values in the generated controlplane.yaml, 
for example the cluster name, the IP of my node, the disk name, extra mounts for the local-path storage. 
But when I started transferring these changes into the newly generated machine config, 
I realized that it would be quite uncomfortable to do this every time I make an upgrade. 
Then I came across a very helpful page in the Talos documentation: 
The [Reproducible Machine Configuration](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/system-configuration/reproducible-machine-configuration). 
This page describes how you can generate your machine config with all your changes, defined in patch files. 
To have this generation more comfortable (and reproducible) I wrote a little bash script, which takes a list of patch files I define, my secrets.yaml, 
and cluster and node specific environment variables. This script then generates the new machine config. 

The whole process is: first upgrade Talos, then Kubernetes, and finally regenerate the machine config. 
The running nodes are already up to date at this point, but my stored config is not. 
Regenerating it ensures that a later change, a PXE boot or a reinstall doesn't bring back old versions.
So after every upgrade, I can simply regenerate my config to keep it in sync with the cluster. 
And if I want to change something, I edit a patch file, regenerate and apply.

If you're interested in the details, you can find my corresponding repo here: [github.com/tobiLearns/talos-homelab](https://github.com/tobiLearns/talos-homelab)
