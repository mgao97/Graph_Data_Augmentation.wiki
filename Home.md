Welcome to the Graph_Data_Augmentation wiki! Some tutorials and papers are listed below.

Tutorial:

SDM 2023 [SDM'23](https://github.com/zhao-tong/SDM2023_Graph_Data_Augmentation_Tutorial)


Papers:

[1] Zhao T, Liu Y, Neves L, et al. Data augmentation for graph neural networks. In Proceedings of the AAAI Conference on Artificial Intelligence. 2021, 35(12): 11015-11023. [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/17315) | [Code](https://github.com/zhao-tong/GAug)

* This work studies graph data augmentation for GNN-based node classification by introducing link predictor. 
* This work proposed two methods: GAug-M and GAug-O to introduce more homophilic structure in the given graph. 
8 GAug-M uses a link predictor and then select intra-class edges and remove inter-class edges. This method is transductive and the link predictor needs to be retrained if the graph changes.
* GAug-O is designed for the inductive senario. It is an end-to-end model which use the random-sampled (Gumbel-Softmax) edges from link predictor and then concat them with the original edges to feed the GNN model for node classification. 

[2] Wang Y, Wang W, Liang Y, et al. Nodeaug: Semi-supervised node classification with data augmentation. In Proceedings of the 26th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining. 2020: 207-217. [Paper](https://bhooi.github.io/papers/nodeaug_kdd20.pdf)

* This work proposed three strategies (replacing node attributes; removing edges; adding edges) for graph node augmentation.
* This work introduce a subgraph mini-batch training way for the scalibility of the proposed method.

[3] Ding K, Xu Z, Tong H, et al. Data augmentation for deep graph learning: A survey. ACM SIGKDD Explorations Newsletter, 2022, 24(2): 61-77. [Paper](https://dl.acm.org/doi/abs/10.1145/3575637.3575646)

[4] Zhao T, Jiang T, Shah N, et al. A synergistic approach for graph anomaly detection with pattern mining and feature learning. IEEE Transactions on Neural Networks and Learning Systems, 2021, 33(6): 2393-2405. [Paper](https://tzhao.io/files/papers/TNNLS21_pamful.pdf)

[5] Zhao T, Jin W, Liu Y, et al. Graph data augmentation for graph machine learning: A survey. arXiv preprint arXiv:2202.08871, 2022. [Paper](https://arxiv.org/pdf/2202.08871.pdf)

[6] Zhao T, Liu G, Wang D, et al. Learning from counterfactual links for link prediction. In Proceedings of the International Conference on Machine Learning. PMLR, 2022: 26911-26926. [Paper](https://proceedings.mlr.press/v162/zhao22e/zhao22e.pdf)

[7] Zhao T, Ni B, Yu W, et al. Action sequence augmentation for early graph-based anomaly detection. In Proceedings of the 30th ACM International Conference on Information & Knowledge Management. 2021: 2668-2678. [Paper](https://arxiv.org/pdf/2010.10016.pdf)

