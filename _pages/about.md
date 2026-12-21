---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a second-year PhD student (fourth-year of Master-PhD Continuous Program) in the College of Computer Science at [Zhejiang University](https://www.zju.edu.cn/english/). I have published some papers at the top international AI conferences with total google scholar citations <a href='https://scholar.google.com/citations?user=VsZaHKIAAAAJ'><img id="total_cit_badge" alt="Google Scholar citations" src="https://img.shields.io/endpoint?url={{ url | url_encode }}&cacheSeconds=300&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>. My research interess includes Efficient AI, MLLM and Vision Understanding.


# 🔥 News
- *2026.12*: &nbsp;🎉🎉 1 paper accepted to AAAI 2027.
- *2026.08*: &nbsp;🎉🎉 1 paper accepted to EMNLP 2026 Main.
- *2026.07*: &nbsp;🎉🎉 1 paper accepted to ACM MM 2026 <span style="color:red">**Oral**</span>!
- *2026.05*: &nbsp;🎉🎉 1 paper accepted to IJCAI 2026 <span style="color:red">**Oral**</span>!
- *2026.04*: &nbsp;🎉🎉 1 paper accepted to ACL 2026.
- *2026.01*: &nbsp;🎉🎉 1 paper accepted to ICLR 2026.
- *2025.11*: &nbsp;🎉🎉 1 paper for MLLM efficient inference accepted to AAAI 2026.
- *2025.05*: &nbsp;🎉🎉 1 paper accepted to ACL 2025 Main.
- *2025.04*: &nbsp;🎉🎉 TaoAvatar selected as CVPR 2025 <span style="color:red">**Highlight**</span>!
- *2025.02*: &nbsp;🎉🎉 TaoAvatar accepted to CVPR 2025.
- *2024.12*: &nbsp;🎉🎉 1 paper accepted to AAAI 2025.
- *2024.05*: &nbsp;🎉🎉 1 paper accepted to ACM MM 2024.

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2026</div><img src='images/AccKV.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[AccKV: Towards Efficient Audio-Video LLMs Inference via Adaptive-Focusing and Cross-Calibration KV Cache Optimization](https://arxiv.org/abs/2511.11106)  
**Zhonghua Jiang**, Kui Chen, Kunxi Li, Keting Yin, Yiyun Zhou, Zhaode Wang, Chengfei Lv, Shengyu Zhang 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2025 Main</div><img src='images/MadaKV.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MadaKV: Adaptive Modality-Perception KV Cache Eviction for Efficient Multimodal Long-Context Inference](https://aclanthology.org/2025.acl-long.652/)  
Kunxi Li\*, **Zhonghua Jiang\***, Zhouzhou Shen, Zhaode Wang, chengfei lv, Shengyu Zhang, Fan Wu, Fei Wu 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2025</div><img src='images/FedCFA.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[FedCFA: Alleviating Simpson’s Paradox in Model Aggregation with Counterfactual Federated Learning](https://github.com/hua-zi/FedCFA/)  
**Zhonghua Jiang**, Jimin Xu, Shengyu Zhang, Tao Shen, Jiwei Li, Kun Kuang, Haibin Cai, Fei Wu 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026 Main</div><img src='images/FlowMM.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[FlowMM: Cross-Modal Information Flow Guided Kv Cache Merging for Efficient Multimodal Context Inference](https://arxiv.org/abs/2511.05534)  
Kunxi Li, Yufan Xiong, **Zhonghua Jiang**, Yiyun Zhou, Zhaode Wang, Chengfei Lv, Shengyu Zhang 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACM MM 2026 (Oral)</div><img src='images/VertiKV.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[VertiKV: Vertical-Integrity KV Cache Compression for Efficient Multimodal Long-Context Inference](https://dl.acm.org/doi/10.1145/3767308.3835781
        
        
        
        )  
YuFan Xiong, Kunxi Li, Sihao Liu, **Zhonghua Jiang**, Zhaode Wang, chengfei lv, Shengyu Zhang 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCAI 2026 (Oral)</div><img src='images/a3b2.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A$_3$B$_2$: Adaptive Asymmetric Adapter for Alleviating Branch Bias in Vision-Language Image Classification with Few-Shot Learning](https://arxiv.org/abs/2605.13161)  
Yiyun Zhou, **Zhonghua Jiang**, Wenkang Han, Kunxi Li, Mingjing Xu, Chang Yao, Jingyuan Chen

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2026</div><img src='images/RetentiveKV.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[RetentiveKV: State-Space Memory for Uncertainty-Aware Multimodal KV Cache Eviction](https://aclanthology.org/2026.findings-acl.934/).  
Sihao Liu, YuFan Xiong, **Zhonghua Jiang**, Zhaode Wang, chengfei lv, Shengyu Zhang

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/inhernet.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Beyond Student: An Asymmetric Network for Neural Network Inheritance](https://openreview.net/forum?id=mp67iSM7qn)  
Yiyun Zhou, Jingwei Shi, Mingjing Xu, **Zhonghua Jiang**, Jingyuan Chen 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='images/SARe.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SARe: Structure-Aware Large-Scale 3D Fragment Reassembly](https://cyber-loafing.github.io/SARe/)  
Hanze Jia, Chunshi Wang, Yuxiao Yang, **Zhonghua Jiang**, Yawei Luo, Shuainan Ye, Tan Tang

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2025 Highlight</div><img src='images/TaoAvatar.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TaoAvatar: Real-Time Lifelike Full-Body Talking Avatars for Augmented Reality via 3D Gaussian Splatting](https://pixelai-team.github.io/TaoAvatar/)  
Jianchuan Chen, Jingchuan Hu, Gaige Wang, **Zhonghua Jiang**, Tiansong Zhou, Zhiwen Chen, Chengfei Lv 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACM MM 2024</div><img src='images/GaussianTalker.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[GaussianTalker: Speaker-specific Talking Head Synthesis via 3D Gaussian Splatting](https://pixelai-team.github.io/GaussianTalker/)  
Hongyun Yu, Zhan Qu, Qihang Yu, Jianchuan Chen, **Zhonghua Jiang**, Zhiwen Chen, Shengyu Zhang, Jimin Xu, Fei Wu, chengfei lv, Gang Yu 

</div>
</div>

<!--
- <a><img src="https://img.shields.io/badge/ACL-2025_Main-blue"></a> [MadaKV: Adaptive Modality-Perception KV Cache Eviction for Efficient Multimodal Long-Context Inference](https://aclanthology.org/2025.acl-long.652/).  
  Kunxi Li\*, **Zhonghua Jiang\***, Zhouzhou Shen, Zhaode Wang, chengfei lv, Shengyu Zhang, Fan Wu, Fei Wu

- <a><img src="https://img.shields.io/badge/CVPR-2025_Highlight-blue"></a> [TaoAvatar: Real-Time Lifelike Full-Body Talking Avatars for Augmented Reality via 3D Gaussian Splatting](https://pixelai-team.github.io/TaoAvatar/).  
  Jianchuan Chen, Jingchuan Hu, Gaige Wang, **Zhonghua Jiang**, Tiansong Zhou, Zhiwen Chen, Chengfei Lv

- <a><img src="https://img.shields.io/badge/ACM_MM-2024-blue"></a> [GaussianTalker: Speaker-specific Talking Head Synthesis via 3D Gaussian Splatting](https://pixelai-team.github.io/GaussianTalker/).  
  Hongyun Yu, Zhan Qu, Qihang Yu, Jianchuan Chen, **Zhonghua Jiang**, Zhiwen Chen, Shengyu Zhang, Jimin Xu, Fei Wu, chengfei lv, Gang Yu

- <a><img src="https://img.shields.io/badge/ACM_MM_(Oral)-2026-blue"></a> [VertiKV: Vertical-Integrity KV Cache Compression for Efficient Multimodal Long-Context Inference](https://zhonghuajiang.github.io/).  
  YuFan Xiong, Kunxi Li, Sihao Liu, **Zhonghua Jiang**, Zhaode Wang, chengfei lv, Shengyu Zhang

- <a><img src="https://img.shields.io/badge/ACL-2026-blue"></a> [RetentiveKV: State-Space Memory for Uncertainty-Aware Multimodal KV Cache Eviction](https://aclanthology.org/2026.findings-acl.934/).  
  Sihao Liu, YuFan Xiong, **Zhonghua Jiang**, Zhaode Wang, chengfei lv, Shengyu Zhang
-->

- <a><img src="https://img.shields.io/badge/IEEE_WCL-2023-blue"></a> [An Improved Spectrum Trading Design Based on Dynamic Credit Aggregate-Signature Blockchain](https://ieeexplore.ieee.org/document/10017343).  
  Yingan Zhou, Lisu Yu, **Zhonghua Jiang**, Zhongkuan Zhi, Jiawen Kang, Zhu Han

# 🎖 Honors and Awards
- *2025.10* Excellent Practical Achievements of Graduate Students at Zhejiang University, First Prize.
- *2024.12* Graduate of Merit A Performance, Award of Honor for Graduate of Zhejiang University.
- *2024.10* RSNA 2024 Lumbar Spine Degenerative Classification in Kaggle, Silver Medal.
- *2023.08* The 2nd CCF "PILOT CUP" Quantum Computing Programming Challenge, Third Prize.
- *2023.06* Outstanding graduate of Nanchang University.
- *2019-2023* Model Student Exemplar, Special-class Scholarship of Nanchang University.

# 📖 Educations
- *2025.09 - 2028.06(prediction)*, Ph.D Student, Artificial Intelligence, the State Key Lab of CAD&CG, Zhejiang University.
- *2023.09 - 2025.09*, Master, Software Engineering, Institute of Artificial Intelligence, Zhejiang University.
- *2019.09 - 2023.06*, Undergraduate, Internet of Things Engineering, Nanchang University. 

# 💬 Professional Services
- **Reviewer/Program Committee of Conferences:** ACM-MM 2024, MMAsia 2024, ACM-MM 2025, MMAsia 2025, AAAI 2026, ICML 2026(outstanding reviewer), ACM-MM 2026, AAAI 2027, ICLR 2027, WWW 2027, CVPR 2027  
- **Invited Reviewer of Journals:**
  - IEEE Transactions on Fuzzy Systems (TFS)
  - Transactions on Machine Learning Research (TMLR)

# 💻 Internships
- *2024.01 - 2025.09*, [Alibaba, Taobao and Tmall Group](https://talent.taotian.com/)  <img src='./images/ali.png' style="width: 5em;">, Hangzhou.
- *2023.09 - 2024.01*, [Shanghai Institute for Advanced Study - Zhejiang University](http://sias.zju.edu.cn/main.htm)  <img src='./images/zju.png' style="width: 5em;">.

<div style="text-align: center;">
  <a href='https://mapmyvisitors.com/web/1c06l'  title='Visit tracker'><img src='https://mapmyvisitors.com/map.png?cl=ffffff&w=300&t=tt&d=rrw4fF85b2rVhvDNSiLVW0QcD868HQGKnMSLqD7Xoz0'/></a>
</div>
