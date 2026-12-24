---
title: Home
layout: home
---

<section id="news" aria-labelledby="news-title">
  <h2 id="news-title">News</h2>
  <ul class="news">
    <li><span class="date">Sep 2026</span><span>Began my Ph.D. in Computer Science and Engineering at UC San Diego, advised by Prof. Dan Fu.</span></li>
    <li><span class="date">Apr 2026</span><span>Released <a href="https://arxiv.org/abs/2604.19157">SAW-INT4</a>, our work on 4-bit KV-cache quantization for LLM serving.</span></li>
    <li><span class="date">Sep 2025</span><span><strong>DUO</strong> was accepted to NeurIPS 2025.</span></li>
    <li><span class="date">Jun 2025</span><span><strong>STZ</strong> was accepted to SC 2025.</span></li>
  </ul>
</section>

<section id="blog" aria-labelledby="blog-title">
  <h2 id="blog-title">Blog</h2>
  <ul class="posts">
    <li>
      <span class="date">Dec 2026</span>
      <div>
        <a class="post-title" href="/p/e9f99e19773d/">Streaming Block Diffusion</a>
        <p class="post-note">A block diffusion language model finishes one block before it starts the next. Starting the next one early makes the same weights write twice as many tokens per second for a single request, with no loss of accuracy. The gain fades as the batch grows.</p>
      </div>
    </li>
  </ul>
</section>

<section id="publications" aria-labelledby="publications-title">
  <h2 id="publications-title">Selected Publications</h2>
  <ol class="papers">
    <li>
      <span class="paper-title">SAW-INT4: System-Aware 4-Bit KV-Cache Quantization for Real-World LLM Serving</span>
      <p class="authors"><strong>Jinda Jia</strong>, Jisen Li, Zhongzhu Zhou, Jung Hwan Heo, Jue Wang, Tri Dao, Shuaiwen Leon Song, Ben Athiwaratkun, Chenfeng Xu, Tianyi Zhang, Xiaoxia Wu</p>
      <p class="venue">arXiv preprint, 2026</p>
      <div class="paper-links"><a href="https://arxiv.org/abs/2604.19157">Paper</a> · <a href="https://github.com/togethercomputer/saw-int4">Code</a></div>
      <p class="paper-note">System-aware INT4 KV-cache quantization with block-diagonal Hadamard rotation for efficient LLM serving.</p>
    </li>
    <li>
      <span class="paper-title">DUO: No Compromise to Accuracy Degradation</span>
      <p class="authors"><strong>Jinda Jia</strong>, Cong Xie, Fanjiang Ye, Hao Feng, Hanlin Lu, Daoce Wang, Haibin Lin</p>
      <p class="venue">NeurIPS 2025</p>
      <p class="paper-note">Overlaps a high-precision gradient communication step with computation to retain accuracy under low-bit quantization.</p>
    </li>
    <li>
      <span class="paper-title">SDP4Bit: Toward 4-bit Communication Quantization in Sharded Data Parallelism for LLM Training</span>
      <p class="authors"><strong>Jinda Jia</strong>, Cong Xie, Hanlin Lu, Daoce Wang, Hao Feng, Chengming Zhang, Baixi Sun, Haibin Lin, Zhi Zhang, Xin Liu, Dingwen Tao</p>
      <p class="venue">NeurIPS 2024</p>
      <div class="paper-links"><a href="https://openreview.net/forum?id=PEEqnXlSCk">Paper</a> · <a href="https://github.com/jindajia/SDP4Bit">Code</a></div>
      <p class="paper-note">4-bit weight and gradient communication for efficient sharded LLM training.</p>
    </li>
    <li>
      <span class="paper-title">COMPSO: Optimizing Gradient Compression for Distributed Training with Second-Order Optimizers</span>
      <p class="authors">Baixi Sun, Weijin Liu, J. Gregory Pauloski, Jiannan Tian, <strong>Jinda Jia</strong>, Daoce Wang, Boyuan Zhang, Mingkai Zheng, Sheng Di, Sian Jin, Zhao Zhang, Xiaodong Yu, Kamil A. Iskra, Pete Beckman, Guangming Tan, Dingwen Tao</p>
      <p class="venue">PPoPP 2025</p>
    </li>
    <li>
      <span class="paper-title">BirdMoE: Reducing Communication Costs for Mixture-of-Experts Training Using Load-Aware Bi-random Quantization</span>
      <p class="authors">Donglei Wu, Weihao Yang, Xiangyu Zou, <strong>Jinda Jia</strong>, Dingwen Tao, Wen Xia, Zhihong Tian</p>
      <p class="venue">DAC 2025</p>
      <div class="paper-links"><a href="https://dl.acm.org/doi/10.1109/DAC63849.2025.11132853">Paper</a></div>
    </li>
    <li>
      <span class="paper-title">STZ: A High Quality and High Speed Streaming Lossy Compression Framework for Scientific Data</span>
      <p class="authors">Daoce Wang, Pascal Grosset, Jesus Pulido, Jiannan Tian, Tushar M. Athawale, <strong>Jinda Jia</strong>, Baixi Sun, Boyuan Zhang, Sian Jin, Kai Zhao, James Ahrens, Fengguang Song</p>
      <p class="venue">SC 2025</p>
      <div class="paper-links"><a href="https://arxiv.org/abs/2509.01626">Paper</a></div>
    </li>
  </ol>
</section>

<section id="experience" aria-labelledby="experience-title">
  <h2 id="experience-title">Experience</h2>
  <div class="entry"><span class="date">May–Jul 2026</span><div><h3>Applied Deep Learning Research Intern · NVIDIA</h3><p>Worked with Tijmen Blankevoort on NVFP4 quantization and expert-parallel communication quantization with NVFP4.</p></div></div>
  <div class="entry"><span class="date">Oct 2025–May 2026</span><div><h3>Research Intern · Together AI</h3><p>Worked on KV-cache quantization in SGLang.</p></div></div>
  <div class="entry"><span class="date">May–Aug 2025</span><div><h3>Research Intern · ByteDance Seed Infra</h3><p>Worked on hybrid LocalSGD-HSDP for hierarchical communication reduction.</p></div></div>
  <div class="entry"><span class="date">Aug 2023–Jul 2026</span><div><h3>Research Assistant · Indiana University Bloomington</h3><p>Worked on communication compression for LLM training.</p></div></div>
  <div class="entry"><span class="date">Jul 2020–Jul 2021</span><div><h3>iOS Developer · Meituan</h3></div></div>
</section>

<section id="background" aria-labelledby="background-title">
  <h2 id="background-title">Background</h2>
  <div class="entry"><span class="date">2026–present</span><div><h3>Ph.D. in Computer Science and Engineering · UC San Diego</h3><p>Advised by Prof. Dan Fu.</p></div></div>
  <div class="entry"><span class="date">2024–2026</span><div><h3>Ph.D. studies in Computer Engineering · Indiana University Bloomington</h3></div></div>
  <div class="entry"><span class="date">2021–2022</span><div><h3>M.S. in Computer Science · University of Florida</h3></div></div>
  <div class="entry"><span class="date">2016–2020</span><div><h3>B.S. in Software Engineering · Shandong University</h3></div></div>
</section>
