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


<div id="yg-profile" markdown="0" lang="en">
  <p class="yg-bio">I’m a Senior Researcher on the Kling Video team at Kling AI, working on model architecture and Pre-Training for video generation foundation models, including <strong>Kling 4.5</strong>. Previously, I was an Algorithm Expert at ByteDance, responsible for pretraining a series of video foundation models for <strong>Waver-AVGen</strong>.</p>
  <h2 id="experience">Experience</h2>
  <section class="yg-entry">
    <div class="yg-row">
      <div>
        <h3 id="kling-video--kling-ai">Kling Video · Kling AI</h3>
        <p class="yg-role">Senior Researcher</p>
      </div>
      <!-- <span class="yg-date">YYYY.MM – Present</span> -->
    </div>
    <p>Architecture design and pretraining for video foundation models. <strong>Kling 4.5 Preview</strong> ranked <strong>#1</strong> on both the <a href="https://artificialanalysis.ai/video/leaderboard/text-to-video">Text-to-Video</a> and <a href="https://artificialanalysis.ai/video/leaderboard/image-to-video">Image-to-Video</a> leaderboards from Artificial Analysis (With Audio, December 2026).</p>
    <!-- TODO: 最近一版里你亲自做的架构改动。Designed [component] to [solve a specific problem]. -->
    <!-- TODO: 最近一次预训练中可以公开的结果。Changed [training method], improving [metric] from [baseline] to [result] at [comparable budget]. -->
  </section>
  <section class="yg-entry">
    <div class="yg-row">
      <div>
        <h3 id="waver--bytedance"><a href="https://github.com/FoundationVision/Waver"><strong>Waver</strong></a> · ByteDance</h3>
        <p class="yg-role">Algorithm Expert</p>
      </div>
      <!-- <span class="yg-date">YYYY.MM – YYYY.MM</span> -->
    </div>
    <p>Responsible for pretraining multiple <strong>Waver-AVGen</strong> models for joint audio and video generation.</p>
    <!-- TODO: 补充一项具体的预训练工作及可公开的结果。Developed [method] for [training stage], enabling [capability]. -->
  </section>
  <section class="yg-entry">
    <div class="yg-row">
      <div>
        <h3 id="meituan"><a href="https://github.com/meituan-longcat/LongCat-Video"><strong>LongCat-Video</strong></a> · Meituan</h3>
        <p class="yg-role">Algorithm Engineer</p>
      </div>
      <span class="yg-date">2022.03 – 2025.09</span>
    </div>
  </section>
  <section class="yg-entry">
    <div class="yg-row">
      <h3 id="beihang-university">Beihang University</h3>
      <span class="yg-date">2022</span>
    </div>
    <p class="yg-role">M.S., School of Computer Science and Engineering</p>
    <p>Advisors: Prof. <a href="https://sites.google.com/site/xingxingwei1988/">Xingxing Wei</a> and Prof. <a href="https://scse.buaa.edu.cn/info/1078/5211.htm">Bo Li</a>.</p>
    <ul class="yg-placements">
      <li class="yg-row"><span><strong>Research Intern</strong> · <a href="https://yc.alibaba.com/taji#/home">TAJI</a>, Alibaba Security</span><span class="yg-date">2021.06 – 2021.09</span></li>
      <li class="yg-row"><span><strong>Research Intern</strong> · <a href="https://ur.tencent.com/talent/program">Rhinoceros Bird Project</a>, Tencent</span><span class="yg-date">2020.08 – 2021.06</span></li>
    </ul>
  </section>
  <section class="yg-entry">
    <div class="yg-row">
      <h3 id="xidian-university">Xidian University</h3>
      <span class="yg-date">2019</span>
    </div>
    <p class="yg-role">B.E., School of Computer Science · Ranked 1st out of 600</p>
  </section>
</div>


# 🔥 News
- *2026.12*: &nbsp;🎉🎉 **Kling 4.5 Preview** ranked **#1** on AA’s [Text-to-Video](https://artificialanalysis.ai/video/leaderboard/text-to-video) and [Image-to-Video](https://artificialanalysis.ai/video/leaderboard/image-to-video) leaderboards (with audio).
- *2026.12*: &nbsp;🎉🎉 Two papers on Moe Architecture and Streaming Generation are accepted to ICLR 2027.
- *2025.06*: &nbsp;🎉🎉 One paper on Real-time Interactive Head Generation is accepted to ICCV 2025.
- *2024.03*: &nbsp;🎉🎉 Two papers on Head Generation and Audio-Visual Segmentation are accepted to CVPR 2024.
- *2023.11*: I will serve as a reviewer for CVPR 2024.
- *2023.07*: &nbsp;🎉🎉 One paper on deepfake detection is accepted to ICCV 2023. 

# 📝 Publications 
<div class="paper-box">
  <div class="paper-box-image"><div><div class="badge">Technical Report</div><img src="images/alive.png" alt="ALIVE audio-video generation" width="80%"></div></div>
  <div class="paper-box-text" markdown="1">
[**ALIVE: Animate Your World with Lifelike Audio-Video Generation**](https://arxiv.org/abs/2602.08682)

**<u>Ying Guo</u>**, Qijun Gan, Yifu Zhang, Jinlai Liu, Yifei Hu, Pan Xie, Dongjun Qian, Yu Zhang, Ruiqi Li, Yuqi Zhang, Ruibiao Lu, Xiaofeng Mei, Bo Han, Xiang Yin, Bingyue Peng, Zehuan Yuan

_ByteDance ALIVE Team, February 2026_

📃[**Paper**](https://arxiv.org/pdf/2602.08682)
  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image"><div><div class="badge">ICLR 2027</div><img src="images/alive_moe.png" alt="Mixture-of-Experts for audio-visual diffusion models" width="80%"></div></div>
  <div class="paper-box-text" markdown="1">
**Rethinking Mixture-of-Experts for Audio-Visual Diffusion Models**

Yang Yang<sup>#</sup>, **<u>Ying Guo</u><sup>#+</sup>**, Xiangqian Yu, Yifei Hu, Dongjun Qian, Boxi Wu, Ke Hu, Tianjiu Yin

_International Conference on Learning Representations (**ICLR 2027**)_

(# denotes co-first authorship; + denotes the project lead)

<!-- TODO: Add the public paper link when available. -->
  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image"><div><div class="badge">ICLR 2027</div><img src="images/alive-avater.png" alt="Alive-Avatar streaming audio-video generation" width="80%"></div></div>
  <div class="paper-box-text" markdown="1">
**Alive-Avatar: Streaming Audio-Video Avatar Generation with Persistent Identity**

Dongjun Qian, Linwei Dong, Yi Liu, Yifei Hu, Xindi Shang, Junqing Lin, **<u>Ying Guo</u>**, Jinlai Liu, Ke Hu, Tianjiu Yin

_International Conference on Learning Representations (**ICLR 2027**)_

<!-- TODO: Add the public paper link when available. -->
  </div>
</div>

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
