# 2027 Kubernetes and AI Standard Architecture

[한국어 버전 보기](README.md)

## Background for the standard architecture selection

We have put together a Kubernetes standard architecture every year since 2022, and for 2027 we split the figure into two chapters. In addition to the **Kubernetes chapter** we have kept updating, we started drawing a new **AI chapter** for AI workloads, and we sized both chapters to A4. The tools in the AI chapter run on the components of the Kubernetes chapter, so we marked the top cell of the Kubernetes chapter as leading into the AI chapter. The AI chapter is drawn for the first time in 2027, so we explain separately in [2027 AI Standard Architecture](ai/README_en.md) how we put its cells together and how to read the figure.<br>
<br>
As we flagged in the 2026 standard architecture, support for Ingress NGINX ended in March 2026.<br>
So in the Kubernetes chapter we have now chosen the Gateway API implementation that we put off deciding in 2026: we set up Cilium and Istio, which were already running as the CNI and the service mesh, to be used as Gateway API implementations as well. Workloads that run untrusted code, such as AI agents, are also growing, and we judged that a **Sandbox Runtime**, which runs Pods in an environment isolated from the host kernel, has become very important, so we added it as a new cell. We also made room for **Accelerator Management** and **Job Queueing**, which AI workloads have in common, and drew new **Certificate Management** and **Event-Driven Pod Autoscaling** cells. We go through each changed or added cell in detail in [2027 Kubernetes Standard Architecture](k8s/README_en.md).<br>
<br>
As this shows, Kubernetes is used for many purposes by organically connecting the various container applications that run on it, rather than as a single product, so mature projects are a very important part of it. The graduated projects of the Cloud Native Computing Foundation (CNCF) are one example of such mature projects. As of November 10, 2026, there are 41 graduated projects in total, and seven projects graduated in 2026 alone: Kyverno, OpenTelemetry, Buildpacks, Kubeflow, Karmada, NATS, and KubeVirt.

![2026 cncf-graduated-by-timeline](img/2026Nov10-graduated.cncf.io.png)
[Figure 1] **CNCF Graduated Projects by Timeline (as of November 10, 2026)**

Beyond the graduated projects, using Kubernetes for each purpose means understanding and choosing among many products. The figure below shows the products registered in the CNCF Landscape. Compared with the same figure in the 2026 standard architecture, the number of products in it grew from 926 to 998 in one year, and tools used to run AI agents, such as Agent Substrate, OpenShell, and gVisor, also became new CNCF Sandbox projects.<br> <br>
![2026 cncf landscape](img/2026Nov23-landscape.cncf.io.png)
[Figure 2] **Products Provided by CNCF (as of November 23, 2026)**

<br>Even if you use managed Kubernetes (EKS, AKS, GKE), some of the products above may already be built into it. Even when they are not, the open source versions are often applied directly to managed Kubernetes, so knowing and using these products also helps you understand managed Kubernetes better.<br>
<br>
The criteria for selecting these products are not much different from previous years. We showed the graduated projects in Figure 1 as an example of mature projects, but we chose products based on whether a technology fits the market well today rather than on which foundation a project belongs to. To do this, we checked **user interest**, **community interest**, **sustainability**, and **maturity**. We judged user interest by managed Kubernetes support and published adoption cases, community interest by the number of recent contributors and its trend, and sustainability by changes in the license and in who maintains the project. For maturity, we used CNCF graduation, the time since version 1.0, the API stage, and results measured directly as evidence. We also gave products with public case studies in Korea slightly higher priority when deciding what to put in the figure. As a result, we kept Vault, which has such case studies, in the Secrets Management cell. OpenBao, forked from Vault, has adoption cases outside Korea, but case studies in Korea were hard to find, so we left it out of the figure and introduce it in the text instead. Conversely, public production case studies in Korea were hard to find for gVisor and Kata Containers, but we put them in the figure because of our judgment above that sandbox runtimes have become important.<br>
<br>
As in the 2026 standard architecture, what matters here is that if you already have a configuration and products that work well, **the products you have configured now are the best configuration for your business**. For the same reason, although we titled this a standard, it is in practice closer to the products that fit the current market, in other words a trend. Finally, to reach the goal of running Kubernetes stably and conveniently, we actively took in various products beyond open source.<br>
<br>
For these reasons, please read the products introduced in each chapter as a guide for those starting with Kubernetes, or as material you can refer to when putting together a new setup. Some are already de facto standards, but depending on the situation, some products were selected to fit the Korean market. For example, Helm, Argo CD, Harbor, Prometheus, and Grafana are at a level where there is no need to deliberate over the choice, while the others may change somewhat depending on the nature of your business. If you are thinking about how to combine Kubernetes components in 2027, the [2027 Kubernetes Standard Architecture](k8s/2027-k8s-stnd-arch.en.pdf) should help a great deal. If you are thinking about which direction to take for AI workloads, the [2027 AI Standard Architecture](ai/2027-ai-stnd-arch.en.pdf) should help in the same way.<br>

<table>
<tr>
<td colspan="2"><img src="img/2027-ai-k8s-stnd-arch-side-by-side.en.png" alt="2027 ai and k8s thumbnail" width="970"></td>
</tr>
<tr>
<td width="50%" align="center">[Figure 3] <b>2027 AI Standard Configuration</b> (<a href="ai/README_en.md">description</a>, <a href="ai/2027-ai-stnd-arch.en.pdf">pdf original</a>)<br>Other languages: <a href="ai/2027-ai-stnd-arch.ko.pdf">한국어</a>, <a href="ai/2027-ai-stnd-arch.es.pdf">Español</a>, <a href="ai/2027-ai-stnd-arch.zh.pdf">简体中文</a>, <a href="ai/2027-ai-stnd-arch.ja.pdf">日本語</a></td>
<td width="50%" align="center">[Figure 4] <b>2027 Kubernetes Standard Configuration</b> (<a href="k8s/README_en.md">description</a>, <a href="k8s/2027-k8s-stnd-arch.en.pdf">pdf original</a>)<br>Other languages: <a href="k8s/2027-k8s-stnd-arch.ko.pdf">한국어</a>, <a href="k8s/2027-k8s-stnd-arch.es.pdf">Español</a>, <a href="k8s/2027-k8s-stnd-arch.zh.pdf">简体中文</a>, <a href="k8s/2027-k8s-stnd-arch.ja.pdf">日本語</a></td>
</tr>
</table>

We hope this makes it easier in 2027 to get started with Kubernetes or expand its use, and also to build **AI Inference Infrastructure** and an **Agentic AI Platform** on Kubernetes.

The CERT CODES mark and QR code near the bottom of both chapters (in the middle of the bottom cell in the AI chapter, and at the right end of the Integrated Data Visualization Tools cell in the Kubernetes chapter) link to a page that lists discount codes for Linux Foundation certifications.

A particularly large number of cells changed in this edition. If you want to know which candidates we looked at and what we selected or left out and why, see [2027 Kubernetes Standard Architecture Background Briefing](https://kuberneteslab.dev/en/blog/2027-k8s-stnd-arch-backbrief/) and [2027 AI Standard Architecture Background Briefing](https://kuberneteslab.dev/en/blog/2027-ai-stnd-arch-backbrief/).

Hoon Jo, Geunwoo Shim, Seongjoo Moon, Sungmin Lee

- Hoon Jo: [GitHub](https://github.com/sysnet4admin), [LinkedIn](https://www.linkedin.com/in/hoonjo/), [YouTube](https://www.youtube.com/@kuberneteslab), [kuberneteslab.dev](https://kuberneteslab.dev/)
- Geunwoo Shim: [GitHub](https://github.com/gnu-gnu), [LinkedIn](https://www.linkedin.com/in/gnu-shim/)
- Seongjoo Moon: [GitHub](https://github.com/seongjumoon), [LinkedIn](https://www.linkedin.com/in/seongjuishere/)
- Sungmin Lee: [GitHub](https://github.com/sungmincs), [LinkedIn](https://www.linkedin.com/in/sungmincs/)

---

## Book written based on the standard architecture

<a href="https://product.kyobobook.co.kr/detail/S000221973541">
<img src="https://contents.kyobobook.co.kr/pdt/9791140721351.jpg" width="300">
</a>

### Book purchase information
This book is available at online and offline bookstores. (ISBN 979-11-407-2135-1)
- [Kyobo Bookstore](https://product.kyobobook.co.kr/detail/S000221973541) (in Korean)
- [YES24](https://www.yes24.com/product/goods/201050615) (in Korean)
- [Aladin](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=407128509) (in Korean)
