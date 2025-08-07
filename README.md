# Dynamic MNIST
This project systematically investigates the effectiveness of dynamic edge learning in graph 
neural networks (GNNs) compared to conventional static graph architectures and a range of 
edge modification techniques. While traditional GNNs rely on fixed or heuristically modified 
edge structures, our approach employs adaptive edge learning, allowing the model to infer 
and update edge attributes during training. Experimental results across multiple 
benchmarks demonstrate that dynamic edge learning consistently achieves superior 
predictive accuracy and faster convergence relative to both standard and perturbed graph 
configurations. These findings highlight the advantages of end-to-end adaptive edge 
modeling in capturing evolving node relationships, supporting the adoption of dynamic edge 
learning as a robust alternative to fixed or manually modified graph structures.

Graph Neural Networks (GNNs) excel at modeling irregular data by propagating information 
along graph edges. In many applications, however, the graph structure itself is fixed and 
manually defined—potentially leading to suboptimal connectivity that slows training and 
limits accuracy. Recently, dynamic graph learning has emerged as a compelling alternative: 
a small neural module predicts edge strengths on the fly, allowing the model to adapt 
connectivity to both the task and the data distribution. 
In the context of image-based graph learning, the MNIST Superpixels dataset offers a clear 
demonstration platform: each handwritten digit is represented by a modest graph of 
superpixels, with edges originally defined by spatial adjacency. While simple 
modifications—such as pruning edges by intensity difference or constructing k-nearest
neighbor graphs—can improve certain metrics, they remain static and agnostic to the 
learning objective. 
Here, we pivot our entire project around the dynamic graph paradigm. We integrate an 
edge-learner module directly into the GNN, trained end-to-end alongside node-level 
parameters. This module consumes superpixel coordinates and intensity differences to 
output a per-edge weight, effectively learning which connections matter most for 
classification. 
