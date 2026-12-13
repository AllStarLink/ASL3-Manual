# Node Number Extensions (NNX)
A Node Number Extension is a method to expand any issued node number to as many as ten node numbers. The reasons for this are to allow users to assign themselves sequential node numbers while preserving and expanding valuable node number space. The concept is very simple, allow users to optionally expand the length of any of their node numbers by one digit.

## NNX Example
When a user with an existing node number selects to extend the number, they go to the portal and select to **Split** the number **into extensions**, rather than **Request** a new node. The portal converts node xxxxx to xxxxx0 and adds node xxxx1 to the user’s node list. An additional eight NNX nodes may be added for a total of 10 sequential (xxxxx0 thru xxxxx9) node numbers. The reason xxxxx has to be changed to xxxxx0 is because AllStarLink would connect to node xxxxx when attempting to dial node xxxx1.

Example:

```
Initial Node:                       63001
NNX Conversion:                     63001 --> 630010
NNX Node Pool:                      630010 to 630019
```

Once the node user has reconfigured their node computer (if previously registered as xxxxx), both node numbers register, show on the AllStar nodes list, show on stats page, appear in [Allmon3](../allmon3/index.md) and of course can connect or be connected to.   

!!! note "First Time Registration"
    New users that have not yet been issued a node number would **Request** their initial node number first. Then you can **Split** the issued node number into extensions to allow up to ten nodes to be created. See the [Getting Started](../basics/index.md) section of the manual for information on requesting your initial node number.

## Requirements
Use of NNX node numbers is totally optional, but strongly recommended. The prior node request process still exists. Existing and new users may continue to request new node numbers per current policy.

Users who opt to expand an existing node number will need to make configuration changes to their existing node (if configured). That is (using the example numbers above) all references to node 63001 will need to change to 630010. Fortunately, the [`asl-menu`](../user-guide/menu.md) "Node Settings" menu allows you to change a node number, updating rpt.conf, rpt\_http\_registrations.conf, simpleusb.conf, usbradio.conf, voter.conf, extensions.conf, and allmon3.ini (if using [Allmon3](../allmon3/config.md)). Reconfiguring all occurrences of the existing node number is critical. Any oversights may confuse users and put an extra support load on system admins, at least initially.

!!! note "New Node Setup"
    If you are registering for a node number for the first time, it would be wise to extend your node number before you configure your new node for the first time. That way, you can have your xxxxx0 number ready to deploy, without having to reconfigure it after the fact. It also sets you up to easily deploy additional nodes, as your extended node numbers will already be available.

Adding NNX nodes xxxxx1 thru xxxxx9 is the same process as adding any additional node.

## NNX on the AllStarLink Portal
Node Number Extension implementation on the AllStarLink Portal is shown below.
  
### Request Initial Node Number
Before you can complete Node Number Extension, you need an Initial Node Number. See the [Getting Started](../basics/index.md) page for instructions on how to request your Initial Node Number.

### Extend a Node Number
Log in to the [AllStarLink Portal](https://www.allstarlink.org/portal) with your user credentials. From the **Portal** menu, choose **Node Settings**.

![Step 1 Node Settings](img/1_NNX_Node_Settings.png){width="400"}

You will see your current assigned nodes. Click **Manage node numbers** to proceed.

![Step 2 Manage Node Numbers](img/2_NNX_Continue.png){width="400"}

The **Node Numbers** page lists each of your node numbers. Find the node number you want to extend, then click **Split into extensions…**.

![Step 3 Select Node](img/3_NNX_Extend_Continue.png){width="400"}

The next page shows what will change. Confirm that you indeed want to proceed with extending your node number by clicking **Split 63001** (with your own node number).

![Step 4 Confirm Split](img/4_NNX_Extend_Confirm.png){width="400"}

You should see a **Split Done** message when your node has successfully been extended. Click **Node Settings** to continue.

![Step 5 Split Done](img/5_NNX_Success.png){width="400"}

You will be returned to your Nodes page, showing your available node numbers. You should now see that your Initial Node Number has been extended (adding a `0` on the end), and a new node ending in `1` has also been created.

![Step 6 New NNX](img/6_NNX_New_Nodes.png){width="400"}

At this point, you can modify each node as desired. You can re-assign them to different servers, as well as modify their individual node parameters by clicking on the node number. You can now proceed with configuring your node on your actual server, using the [ASL3 Menu](../user-guide/menu.md) to complete your `Node Setup`. 

If you wish to create additional nodes, see the next section.

### Add an Additional NNX Node
From the **Node Settings** page, click **Manage node numbers** to open the **Node Numbers** page.

A node number that has been extended lists its extensions, with the next available one marked **next**. To add it, click the **Add extension** button, which includes the new node number (for example, **Add extension 630012**).

![Step 1 Add New NNX](img/7_NNX_Add.png){width="400"}

On the following screen, check the new node number, then click **Add extension** again to confirm.

![Step 2 Add NNX Confirmation](img/8_NNX_Add_Confirm.png){width="400"}

You should see an **Extension Added** message when your additional node has been added.

![Step 3 Add NNX Success](img/9_NNX_Add_Success.png){width="400"}

Click **Node Settings** to return to your Nodes page, where your new NNX node number will now appear in your Nodes List.

![Step 4 New NNX Nodes List](img/10_NNX_New_Nodes.png){width="400"}

At this point, you can modify each node as desired. You can re-assign them to different servers, as well as modify their individual node parameters by clicking on the node number. You can now proceed with configuring your node on your actual server, using the [ASL3 Menu](../user-guide/menu.md) to complete your `Node Setup`.

### Revert a NNX Back to an INN
Should you decide that you no longer want to use extended node numbers, you can revert back from NNX to a base node number (Initial Node Number).

!!! warning "Deletes All NNX Nodes!!"
    Be warned, proceeding to revert your NNX node back to a base node number **will delete all NNX node numbers**. 

From the **Node Settings** page, click **Manage node numbers** to open the **Node Numbers** page.

Find the node number you wish to revert, then click **Collapse back to 63001…** (with your own node number).

![Step 1 Collapse Extensions](img/11_NNX_Revert.png){width="400"}

Next, you need to confirm that this is indeed what you want to do. The page lists the extensions that will be deleted. Click **Collapse to 63001** to proceed.

![Step 2 Confirm Collapse](img/12_NNX_Revert_Confirm.png){width="400"}

You should see an **Extensions Collapsed** message when your node has been reverted, and all your NNX nodes have been removed.

![Step 3 Extensions Collapsed](img/13_NNX_Revert_Success.png){width="400"}

Click **Node Settings** to return to your Nodes page, and your base node number will now appear in your Nodes List.

![Step 4 Reverted Node List](img/14_NNX_Revert_Nodes.png){width="400"}

### Delete a Base Node Number
If you wish to delete a node entirely from your account, follow the process below. If the node number has been extended, [revert it](#revert-a-nnx-back-to-an-inn) first.

!!! warning "This Will Delete Your Node!"
    This process will delete your node entirely from the AllStarLink database, and return your node number to the pool for re-assignment.

From the **Node Settings** page, click **Manage node numbers** to open the **Node Numbers** page.

![Step 1 Manage Node Numbers](img/2_NNX_Continue.png){width="400"}

Find the node number you wish to delete, then click **Give up 63001…** (with your own node number).

![Step 2 Give Up Node](img/15_NNX_Delete_Primary.png){width="400"}

Next, you will need to confirm that this is indeed what you want to do. Click **Give up 63001** to proceed.

![Step 3 Confirm Give Up](img/17_Delete_Primary.png){width="400"}

At this point, you need to ensure that you wipe the configuration from any server that had this node number configured, as it will continue trying to register with AllStarLink, providing unnecessary strain on our resources.

