---
description: Nodes are the core pieces that make up any workflow in Floyo.
---

# Nodes

Each node does a specific job, like loading a model, generating an image, adjusting a parameter, or passing data along. You connect nodes together to define how things run, step by step.

\
Some nodes are core nodes, built into the system. Others, custom nodes, come from the wider community or are created for specific use cases. You can use any mix of core and custom nodes in your workflow. Custom nodes usually need to be installed and maintained separately, but we're doing that for you.

\
Each node can have inputs and/or outputs. Inputs are always on the left, and outputs on the right. Some nodes are interactive, like letting you upload a file or view a preview directly in the workflow.

### **Node states**

Nodes update their status as the workflow runs. You can see this live by the colored border of the node.\


* Normal: default state
* &#x20;Running: it's currently processing
* Error: something went wrong, often from a missing input or a bad connection
* Missing: the node is not installed or has missing dependancies

<figure><img src="../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

\
These states help you understand what is working and what needs attention.\


### **Connections**

To build a workflow, you connect the output of one node to the input of another. This tells Floyo how data should flow through your workflow.

<figure><img src="../.gitbook/assets/Screenshot 2025-08-07 183613.png" alt=""><figcaption></figcaption></figure>

Only compatible inputs and outputs can connect. For example, you can connect an image output to an image input. The colour will tell you if you can connect the two nodes or not. If two nodes aren't compatible, the connection won't work.

Connections are drawn as lines between nodes in the workflow. They give you a clear, visual map of how your workflow is structured.\
\


