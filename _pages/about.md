---
permalink: /
title: ""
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

I am an Algorithm Engineer in [Waver Team, Bytedance](https://github.com/FoundationVision/Waver). Before that, I was an Algorithm Engineer in Longcat-Video, Meituan. I received my M.S. degree from the School of Computer Science and Engineering, Beihang University in 2022, supervised by Prof. [**Xingxing Wei**](https://sites.google.com/site/xingxingwei1988/) and Prof. [**Bo Li**](https://scse.buaa.edu.cn/info/1078/5211.htm).
I obtained my B.E. degree from the School of Computer Science at Xidian University in 2019, ranking first among 600 students.

<div style="display:none">
I was a research intern from June, 2021 to September, 2021 in the [TAJI](https://yc.alibaba.com/taji#/home) team of Alibaba Security Department, advised by [Yining Lang](https://scholar.google.com/citations?user=b8grj9MAAAAJ), [Dr. Yuan He](https://scholar.google.com/citations?user=cWbXLzgAAAAJ&hl=zh-CN), and [Dr. Hui Xue](https://scholar.google.com/citations?user=lrf-wkQAAAAJ&hl=en). From August, 2020 to June, 2021, I was the project student leader of [Rhinoceros Bird Project](https://ur.tencent.com/talent/program) of Tencent.
</div>

My current research focuses on the foundation model for video generation. Previously, I worked on portraits video generation, including 2D head generation, face animation, face swapping, and Lip-Sync generation. Earlier in my career, I also worked on the deepfake detection and adversarial machine learning (especially real-world physical attacks on face recognition).   

# 💻 Experience
- *2022.03 - 2025.09*, Algorithm Engineer @ Longcat-Video, [Meituan](https://github.com/meituan-longcat/LongCat-Video). 
- *2021.06 - 2021.09*, Research Intern @ [TAJI team](https://baike.baidu.com/item/%E5%A1%94%E7%8E%91/55423774), Security Department, Alibaba. \\
  advised by [Yining Lang](https://scholar.google.com/citations?user=b8grj9MAAAAJ), Dr. [Yuan He](https://scholar.google.com/citations?user=cWbXLzgAAAAJ&hl=zh-CN), and Dr. [Hui Xue](https://scholar.google.com/citations?user=lrf-wkQAAAAJ&hl=en).
- *2020.08 - 2021.06*, Project Student Leader @ Blade team, TEG, [Tencent](https://www.tencent.com/en-us/about.html). \\
   [Rhinoceros Bird Project](https://ur.tencent.com/talent/program), the project theme is analysis of face verification security.

# 🔥 News
- *2025.06*: &nbsp;🎉🎉 One paper on Real-time Interactive Head Generation is accepted to ICCV 2025.
- *2024.03*: &nbsp;🎉🎉 Two papers on Head Generation and Audio-Visual Segmentation are accepted to CVPR 2024.
- *2023.11*: I will serve as a reviewer for CVPR 2024.
- *2023.07*: &nbsp;🎉🎉 One paper on deepfake detection is accepted to ICCV 2023. 

# 📝 Publications 
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2022</div><img src='images/advsticker2.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[Adversarial sticker: A stealthy attack method in the physical world]((https://arxiv.org/abs/2104.06728))

Xingxing Wei (Supervisor),  **<u>Ying Guo</u>**, and Jie Yu

_IEEE Transaction on Pattern Analysis and Machine Intelligence (**TPAMI**), 2022_

📃[**Paper**](https://arxiv.org/pdf/2104.06728)     💾[**Code**](https://github.com/jinyugy21/Adv-Stickers_RHDE)     💾[**VALSE**](https://mp.weixin.qq.com/s/fRRpQuV3fB9s0IEVacnkmQ) (<span style="color:red;">Valse2022 Spotlight</span>)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2022</div><img src='images/rl_sticker.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[Simultaneously Optimizing Perturbations and Positions for Black-box Adversarial Patch Attacks]((https://arxiv.org/abs/2212.12995))

Xingxing Wei (Supervisor),  **<u>Ying Guo</u>**, Jie Yu, Bo Zhang

_IEEE Transaction on Pattern Analysis and Machine Intelligence (**TPAMI**), 2022_

📃[**Paper**](https://arxiv.org/pdf/2212.12995)     💾[**Code**](https://github.com/shighghyujie/newpatch-rl)     💾[**CSIG**](https://mp.weixin.qq.com/s/wiag_5hhyfbAd19s6eXnSw)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='images/pip7.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[ARIG: Autoregressive Interactive Head Generation for Real-time Conversations]((https://arxiv.org/pdf/2507.00472))

**<u>Ying Guo<sup>#+</sup></u>**, Xi liu<sup>#</sup>, Cheng Zhen, Pengfei Yan

_International Conference on Computer Vision (**ICCV**), Honolulu, Hawai'i, 2025_

(# denotes equal contribution; + indicates leading the project)

📃[**Paper**](https://arxiv.org/pdf/2507.00472)     💾[**Homepage**](https://jinyugy21.github.io/ARIG/)
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2024</div><img src='images/customlistener.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[CustomListener: Text-guided Responsive Interaction for User-friendly Listening Head Generation]((https://arxiv.org/abs/2403.00274))

Xi liu<sup>#</sup>, **<u>Ying Guo<sup>#+</sup></u>**, Cheng Zhen, Tong Li, Yingying Ao, Pengfei Yan

_IEEE/CVF Conference on Computer Vision and Pattern Recognition (**CVPR**), Seattle, USA, 2024_

(# denotes equal contribution; + indicates leading the project)

📃[**Paper**](https://arxiv.org/pdf/2403.00274)     💾[**Homepage**](https://customlistener.github.io/)
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2023</div><img src='images/guidespace.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[Controllable Guide-Space for Generalizable Face Forgery Detection]((https://openaccess.thecvf.com/content/ICCV2023/html/Guo_Controllable_Guide-Space_for_Generalizable_Face_Forgery_Detection_ICCV_2023_paper.html))

**<u>Ying Guo</u>**, Cheng Zhen, Pengfei Yan

_International Conference on Computer Vision (**ICCV**), Paris, France, 2023_

📃[**Paper**](https://openaccess.thecvf.com/content/ICCV2023/html/Guo_Controllable_Guide-Space_for_Generalizable_Face_Forgery_Detection_ICCV_2023_paper.html)
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2022, arxiv version</div><img src='images/meaningful_sticker.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[Meaningful adversarial stickers for face recognition in physical world]((https://arxiv.org/abs/2104.06728v1))

**<u>Ying Guo</u>**, Xingxing Wei, Guoqiu Wang, Bo Zhang

_arXiv preprint. Full version accepted by **TPAMI** 2022_

📃[**Paper**](https://arxiv.org/pdf/2104.06728v1) 
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPRW 2022</div><img src='images/sf_deepfake.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[More generalized DFD: Model matters, so does data representation]((https://arxiv.org/pdf/2207.13505))

**<u>Ying Guo</u>**, Yingying Ao, Pengfei Gao

_IEEE Computer Society workshop on Biometrics at **CVPR**, 2022_

📃[**Paper**](https://arxiv.org/pdf/2207.13505)

- Won the 3-rd place in Multi-Forgery Detection Challenge held in CVPR 2022.
</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">INS 2020</div><img src='images/attribute.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[Black-box adversarial attacks by manipulating image attributes]((https://www.sciencedirect.com/science/article/abs/pii/S0020025520310239))

Xingxing Wei (Supervisor),  **<u>Ying Guo</u>**, Bo Li 

_Information Sciences (**INS**), 2020_

📃[**Paper**](https://www.sciencedirect.com/science/article/abs/pii/S0020025520310239) 
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPRW 2021</div><img src='images/r-dti-fgsm.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[Improving adversarial transferability with gradient refining]((https://arxiv.org/abs/2105.04834))

Guoqiu Wang<sup>#</sup>, Huanqian Yan<sup>#</sup>, **<u>Ying Guo</u><sup>#</sup>**, Xingxing Wei

_Adversarial Machine Learning workshop on unrestricted attacks at **CVPR**, 2021_

📃[**Paper**](https://arxiv.org/pdf/2105.04834)

- Won the 2-nd place in attack success rates in Unrestricted Adversarial Attacks Challenge held in CVPR 2021.
</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2024</div><img src='images/avs.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[Cooperation Does Matter: Exploring Multi-Order Bilateral Relations for Audio-Visual Segmentation]((https://arxiv.org/abs/2312.06462))

Qi Yang, Xing Nie, Tong Li, Pengfei Gao, **<u>Ying Guo</u>**, Cheng Zhen, Pengfei Yan, Shiming Xiang

_IEEE/CVF Conference on Computer Vision and Pattern Recognition (**CVPR**), Seattle, USA, 2024_

📃[**Paper**](https://arxiv.org/pdf/2312.06462)     💾[**Homepage**](https://yannqi.github.io/AVS-COMBO/)     💾[**Code**](https://github.com/yannqi/COMBO-AVS) 

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TOMM 2024</div><img src='images/hanqin.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[Audio-Visual Contrastive Pre-train for Face Forgery Detection]((https://dl.acm.org/doi/abs/10.1145/3651311))

Hanqing Zhao, Wenbo Zhou, Dongdong Chen, Weiming Zhang, **<u>Ying Guo</u>**, Zhen Cheng, Pengfei Yan, Nenghai Yu

_ACM Transactions on Multimedia Computing, Communications, and Applications (**TOMM**), 2024_

📃[**Paper**](https://dl.acm.org/doi/abs/10.1145/3651311)
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arxiv 2024</div><img src='images/drawaudio.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[Draw an Audio: Leveraging Multi-Instruction for Video-to-Audio Synthesis]((https://arxiv.org/pdf/2409.06135))

Qi Yang, Binjie Mao, Zili Wang, Xing Nie, Pengfei Gao, **<u>Ying Guo</u>**, Cheng Zhen, Pengfei Yan, Shiming Xiang

_arxiv, 2024_

📃[**Paper**](https://arxiv.org/pdf/2409.06135)
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICME 2023</div><img src='images/drnet.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
[DR-Net: Multi-View Face Synthesis by Dual Representation]((https://ieeexplore.ieee.org/abstract/document/10219741))

Xianliang Huang, Yining Lang, **<u>Ying Guo</u>**, Yuan He, Hui Xue, Li Zhao, Shuigeng Zhou

_IEEE International Conference on Multimedia and Expo (**ICME**), 2023_

📃[**Paper**](https://ieeexplore.ieee.org/abstract/document/10219741)
</div>
</div>



# 🎖 Honors and Awards
- China National Scholarship $\times3$, 2016, 2017, 2018.
- Beijing Outstanding Graduates, 2022.
- Shenzhen Stock Exchange Scholarship, 2021.
- First-class scholarship for Beihang graduate students, 2021.
- Three Outstanding Students of Beihang University, 2021.
- Outstanding Graduate Student of Beihang University, 2020.
- Meritorious Winners of The Interdisciplinary Contest in Modeling (ICM). 


# 💬 Services and Invited Talks
**Reviewer** for: CVPR, AAAI, TMM, IJCAI, etc.

**Talks**:
- *2024.06*, CVPR分享会 (美团技术团队). [video](https://www.bilibili.com/video/BV15n4y1X7D2/?spm_id_from=333.999.0.0)
- *2023.03*, CSIG (中国图象图形学学会). [page](https://mp.weixin.qq.com/s/wiag_5hhyfbAd19s6eXnSw)
- *2022.09*, VALSE - Paper quick overview. [video](https://www.bilibili.com/video/BV1Vd4y167cA/)
