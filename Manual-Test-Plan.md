# Overview

Most of the function tests in Longhorn has been covered by the automation test.

But sometimes it's hard to test certain scenarios in the Automation test, so we have this list of manual testing which should be done before the release.

We're also working on converting the manual tests to the automation test as well.

# Test cases

The `controller` below is referring to the Longhorn Engine working as the controller. It's not the Kubernetes controller in the Longhorn Manager.

## Physical node down
1. One physical node down should result in the state of that node change to `Down`
2. When using with CSI driver, one node with controller and pod down should result in Kubernetes migrate the pod to another node, and Longhorn volume should be able to be used on that node as well.
3. Reboot the node that the controller attached to. After reboot complete, the volume should be reattached to the node.

## Longhorn Upgrade test
Old version with both attached volumes and detached volumes. After upgrade:
1. Check the contents of the attached volumes are good.
1. If it's a live upgrade, delete one replica of an existing volume. It should be rebuilt without issue.
1. Manager cannot do anything about the attached volumes except detaching it.
1. Manager cannot live-upgrade the attached volumes if the version is incompatible.
1. Manager cannot reattach an existing volume until the user has upgraded the engine image to a manager supported version.
1. After offline or online (live) engine upgrade, check the contents of the volumes are valid.
1. For the volume never been attached in the old version, check it's attachable after upgrade.

## Kubernetes upgrade test
We also need to cover the Kubernetes upgrade process for supported Kubernetes version, make sure pod and volumes works after a major version upgrade.

## Driver test
In all the following setups, longhorn-tests should pass.
1. Deploy on v1.8, with FlexvolumeDir set to empty. Driver auto-detection should work and choose Flexvolume. FlexvolumeDir auto-detection should work.
2. Deploy on v1.9, set FlexvolumeDir correctly. Driver auto-detection should work and choose Flexvolume. But FlexvolumeDir auto-detection won't work (so need to set the FlexvolumeDir)
3. Deploy on MountPropagation disabled on v1.10, RKE version before https://github.com/rancher/rke/issues/765 resolved. This version has MountPropagation disabled. Driver auto-detection should deploy Flexvolume (instead of CSI) in this version.
3.1. e.g. https://github.com/rancher/rke/commit/2e82c18d4b6fe3afbb3970cbf518b5c0a811bcaa
4. Deploy on normal Kubernetes v1.10. CSI should be deployed.
5. Deploy on normal Kubernetes v1.10 and specify Flexvolume as the driver. Flexvolume should be deployed.

## New Node with Custom Data Directory
1. Make sure that the default `Longhorn` setup has all nodes with
`/var/lib/rancher/longhorn/` as the default Longhorn disk under the `Node`
page. Additionally, check the `Setting` page and make sure that the "Default
Data Path" setting has been set to `/var/lib/rancher/longhorn/` by default.
2. Now, change the "Default Data Path" setting to something else, such as
`/home`, and save the new settings.
3. Add a new node to the cluster with the proper dependencies to run Longhorn.
This step will vary depending on how the cluster has been deployed.
4. Go back to the `Node` page. The page should now list the new `node`.
Expanding the node should show a default disk of whichever directory was
specified in step 2.
