---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
.pubtitle{
    background: #BD666D;
    color: white;
    font-size: 12px;
    padding: 1px 5px 1px 5px;
    border-radius: 15px;
    float: left;
    font-weight: bold;
}
.awardtitle{
    color: #BD666D;
    outline: 2px solid #BD666D;
    outline-offset: -2px;
    font-size: 12px;
    padding: 1px 5px 1px 5px;
    border-radius: 15px;
    float: left;
    font-weight: bold;
}
.font-bold{
    font-weight:bolder;
}
</style>

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>
I am a Researcher at the Department of Computer Science, Guangdong University of Technology. I received my Ph.D. degree from [Jinan University](https://dsc.jnu.edu.cn/) in December 2025 under the supervision of [Prof. Yuhui Deng](https://www.scholat.com/yhdeng). From September 2024 to August 2025, I was a visiting student at the University of Exeter under the supervision of [Prof. Geyong Min](https://experts.exeter.ac.uk/23192-geyong-min). My research interests are centered around cloud computing and AI systems, including Serverless Computing, LLM Serving, Serverless DNN Inference, and Containerized Data Centers. Specifically, I am interested in system design across model checkpointing, loading, and serverless frameworks to enhance performance and efficiency.

I serve as a reviewer for IEEE Transactions on Computers (TC), IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD) and Journal of Supercomputing.

<!-- My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


<!-- # 🔥 News
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

<!-- # 📝 Publications  -->
# Publications 
<div>
(*Corresponding Author)
</div>
<ul>
<li><div class="pubtitle">SoCC 2026</div> &nbsp;<a href="https://doi.org/10.1145/3828161.3857849">Slate: Execution-Aware Checkpointing for Dynamic Pipeline-Parallel LLM Serving.</a> <span class="font-bold">Zhaorui Wu</span>, Xiaoping Li*, Shujie Pang, Yuhui Deng, and Geyong Min.</li>
<li><div class="pubtitle">TC</div> &nbsp;<a href="https://doi.org/10.1109/tc.2026.3758826">Cicada: Enabling Pipeline-Efficient Serverless DNN Inference via Decoupled Management.</a> <span class="font-bold">Zhaorui Wu</span>, Yuhui Deng*, Jia Hu, Lin Cui, Zhen Zhang, Lingfang Zeng, and Geyong Min. [<a href="https://arxiv.org/abs/2502.20959">arXiv</a>]</li>
<li><div class="pubtitle">TCC</div> &nbsp;<a href="https://ieeexplore.ieee.org/document/11260633">Chrono: Efficient Serverless Analytics with Adaptive Fine-grained Partitioning and Shadow Execution.</a> <span class="font-bold">Zhaorui Wu</span>, Yuhui Deng*, Jiande Huang, Qifen Yang, Peng Zhou, and Geyong Min.</li>
<li><div class="pubtitle">TC</div> &nbsp;<a href="https://ieeexplore.ieee.org/abstract/document/10391067/">FaaSBatch: Boosting Serverless Efficiency With In-Container Parallelism and Resource Multiplexing.</a> <span class="font-bold">Zhaorui Wu</span>, Yuhui Deng*, Yi Zhou, Jie Li, Shujie Pang, and Xiao Qin.</li>
<li><div class="pubtitle">TPDS</div> &nbsp;<a href="https://ieeexplore.ieee.org/abstract/document/10275106">HashCache: Accelerating Serverless Computing by Skipping Duplicated Function Execution.</a> <span class="font-bold">Zhaorui Wu</span>, Yuhui Deng*, Yi Zhou, Lin Cui, and Xiao Qin.</li>
<li><div class="pubtitle">ICDCS 2023</div> &nbsp;<a href="https://ieeexplore.ieee.org/abstract/document/10272462">FaaSBatch: Enhancing the Efficiency of Serverless Computing by Batching and Expanding Functions.</a> <span class="font-bold">Zhaorui Wu</span>, Yuhui Deng*, Yi Zhou, Jie Li, and Shujie Pang.</li>
<li><div class="pubtitle">TNSM</div> &nbsp;<a href="https://ieeexplore.ieee.org/abstract/document/9650544">Blender: A Container Placement Strategy by Leveraging Zipf-Like Distribution Within Containerized Data Centers.</a> <span class="font-bold">Zhaorui Wu</span>, Yuhui Deng*, Hao Feng, Yi Zhou, Geyong Min, and Zhen Zhang.</li>
<li><div class="pubtitle">DATE 2021</div> &nbsp;<a href="https://ieeexplore.ieee.org/abstract/document/9474067">Blender: A Traffic-Aware Container Placement for Containerized Data Centers.</a> <span class="font-bold">Zhaorui Wu</span>, Yuhui Deng*, Hao Feng, Yi Zhou, and Geyong Min.</li>
<li><div class="pubtitle">TC</div> &nbsp;<a href="https://doi.org/10.1109/tc.2026.3758512">BOLT: Accelerating Container Image Provisioning of Serverless Computing via Block-Oriented Layer Transfer.</a> Zhanpeng He, Yuhui Deng*, <span class="font-bold">Zhaorui Wu</span>, Xiaolin Lei, Peng Zhou, Lin Cui, Zhen Zhang, and Geyong Min.</li>
<li><div class="pubtitle">TCAD</div> &nbsp;<a href="https://doi.org/10.1109/tcad.2026.3724448">HEAL: A Hierarchical Approach to Shortening Block Open Time on Multi-Tenant SSDs.</a> Hao Xia, Yuhui Deng*, Shujie Pang, Peng Zhou, <span class="font-bold">Zhaorui Wu</span>, Lin Cui, and Zhen Zhang.</li>
<li><div class="pubtitle">TSUSC</div> &nbsp;<a href="https://doi.org/10.1109/tsusc.2025.3549001">An Energy-Aware Virtual Machine Scheduling Approach for Cloud Data Centers.</a> Jie Li, Yuhui Deng*, Zijie Zhong, <span class="font-bold">Zhaorui Wu</span>, Shujie Pang, Lin Cui, and Geyong Min.</li>
<li><div class="pubtitle">TCAD</div> &nbsp;<a href="https://doi.org/10.1109/tcad.2025.3639395">AGCB: Adaptive Garbage Collection for Enhancing Lifetime and Performance of Bit-Alterable Flash Memory.</a> Laifu Zhang, Yuhui Deng*, Peng Zhou, Shujie Pang, <span class="font-bold">Zhaorui Wu</span>, Lin Cui, and Zhen Zhang.</li>
<li><div class="pubtitle">TCAD</div> &nbsp;<a href="https://doi.org/10.1109/tcad.2024.3435681">RDA: A Read-Request Driven Adaptive Allocation Scheme for Improving SSD Performance.</a> Shujie Pang, Yuhui Deng*, <span class="font-bold">Zhaorui Wu</span>, Genxiong Zhang, Jie Li, and Xiao Qin.</li>
<li><div class="pubtitle">TCAD</div> &nbsp;<a href="https://ieeexplore.ieee.org/abstract/document/10430447">Minato: A Read-Disturb-Aware Dynamic Buffer Management Scheme for NAND Flash Memory.</a> Shujie Pang, Yuhui Deng*, Genxiong Zhang, Jiande Huang, and <span class="font-bold">Zhaorui Wu</span>.</li>
<li><div class="pubtitle">TCAD</div> &nbsp;<a href="https://ieeexplore.ieee.org/abstract/document/10178059">FSPDA: A Full Sequence Program Data Allocation Scheme for boosting 3D NAND Flash Read Performance.</a> Shujie Pang, Yuhui Deng*, <span class="font-bold">Zhaorui Wu</span>, Genxiong Zhang, Jie Li and Xiao Qin.</li>
<li><div class="pubtitle">TCAD</div> &nbsp;<a href="https://ieeexplore.ieee.org/abstract/document/10138612">PcGC: A Parity-Check Garbage Collection for Boosting 3D NAND Flash Performance.</a> Shujie Pang, Yuhui Deng*, Genxiong Zhang, Y. Zhou, Xiao Qin, <span class="font-bold">Zhaorui Wu</span>, and Jie Li.</li>
<li><div class="pubtitle">TNSM</div> &nbsp;<a href="https://ieeexplore.ieee.org/abstract/document/10090246">TADRP: Towards Thermal-Aware Data Replica Placement in Data-Intensive Data Centers.</a> J. Li, Yuhui Deng*, Y. Zhou, <span class="font-bold">Zhaorui Wu</span>, Shujie Pang and Geyong Min.</li>
</ul>

<a href='https://scholar.google.com/citations?user=TiIzqbQAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=Total google scholar citations"></a>

<!-- # 🎖 Honors and Awards -->
# Honors and Awards
- *2023.12*, Second Prize for Academic Innovation, 3rd Greater Bay Area Outstanding Graduate Student Thesis Competition
- *2023.09*, Second Prize at Jinan University Graduate Innovation Forum
- *2022.09*, Excellence in Innovation Award at Jinan University Graduate Innovation Forum
- *2019.12*, Third Prize in the 16th Huawei Cup China Graduate Mathematical Modeling Competition
- *2018.09 - 2023.09*, Multiple Recipient of Master's/PhD Academic Scholarship and Outstanding Graduate Student Leader Award

<!-- # 📖 Educations -->
# Experiences
- *2025.12 - Now*, Researcher, Department of Computer Science, Guangdong University of Technology.
- *2024.09 - 2025.08*, Visiting Student, Department of Computer Science, University of Exeter.
- *2021.09 - 2025.12*, Ph.D., Department of Computer Science, Jinan University.
- *2023.07*, Presented "FaaSBatch: Enhancing the Efficiency of Serverless Computing by Batching and Expanding Functions" at ICDCS 2023 in Hong Kong.
- *2020.05 - 2020.08*, Software Engineer Intern in Tencent Inc.
- *2018.09 - 2021.09*, Master, Department of Computer Science, Jinan University.
- *2014.09 - 2018.07*, Bachelor, Department of Computer Science, Neusoft Institute Guangdong.
<!-- # 💬 Invited Talks -->


<!-- # 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->
<hr>
<img alt="last updated" src="https://img.shields.io/github/last-commit/GitHubDiom/GitHubDiom.github.io?color=e8e8e8&label=Last%20Updated&logo=Convertio&logoColor=white&style=flat-square&labelColor=gray">  &nbsp;

<a href="https://info.flagcounter.com/Zgtl"><img src="https://s01.flagcounter.com/count2/Zgtl/bg_FFF899/txt_000000/border_7135CC/columns_5/maxflags_8/viewers_0/labels_0/pageviews_0/flags_0/percent_0/" alt="Flag Counter" border="0"></a>