# 2027년 쿠버네티스와 AI 표준 아키텍처

## 표준 아키텍처 선정 배경

2022년부터 매년 쿠버네티스 표준 아키텍처를 정리해 왔는데, 2027년에는 그림을 2장으로 나누었습니다. 지금까지 갱신해 온 **쿠버네티스 장**에 더해 AI 워크로드를 위한 **AI 장**을 새로 그리기 시작했고 2장 모두 A4 크기로 맞추었습니다. 그리고 AI 장에 있는 도구들은 쿠버네티스 장의 구성 요소를 이용해서 동작하기 때문에 쿠버네티스 장의 맨 위 칸에서 AI 장으로 이어지도록 표시했습니다. AI 장은 2027년에 처음 그리는 그림이라서 칸을 구성한 배경과 그림을 읽는 방법은 [2027년 AI 표준 아키텍처](ai/README.md)에서 따로 정리하겠습니다.<br>
<br>
2026년 표준 아키텍처에서 예고했던 것처럼 Ingress NGINX의 지원이 2026년 3월에 종료되었습니다.<br>
그래서 쿠버네티스 장에서는 2026년에 결정을 미루었던 Gateway API 구현체를 이번에 정했는데, 이미 CNI와 서비스 메시로 운영하던 실리움과 이스티오를 Gateway API 구현체로도 이용하도록 구성했습니다. 이와 함께 AI 에이전트처럼 신뢰할 수 없는 코드를 실행하는 워크로드가 늘어나면서 호스트 커널과 격리된 환경에서 파드(Pod)를 실행하는 **샌드박스 런타임**이 매우 중요해졌다고 판단해서 새 칸으로 추가했습니다. 이 밖에도 AI 워크로드가 공통으로 사용하는 **가속기 관리**와 **작업 큐**를 위한 자리를 만들었고 **인증서 관리**와 **이벤트 기반 파드 자동 확장** 칸도 새로 그렸습니다. 이렇게 바뀌거나 추가된 칸은 [2027년 쿠버네티스 표준 아키텍처](k8s/README.md)에서 하나씩 자세히 다루겠습니다.<br>
<br>
이와 같이 쿠버네티스는 단일 제품으로 존재하는 것이 아니라 쿠버네티스에서 동작하는 다양한 컨테이너 애플리케이션을 유기적으로 연결해서 여러 목적으로 사용하게 되므로 이를 위한 성숙한 프로젝트들은 매우 중요한 요소입니다. 이런 성숙한 프로젝트의 예로 클라우드 네이티브 컴퓨팅 재단(CNCF, Cloud Native Computing Foundation)의 졸업 프로젝트를 들 수 있는데, 2026년 11월 10일을 기준으로 졸업 프로젝트는 총 41개이며 2026년에만 Kyverno, OpenTelemetry, Buildpacks, Kubeflow, Karmada, NATS 그리고 KubeVirt까지 7개 프로젝트가 새로 졸업했습니다.

![2026 cncf-graduated-by-timeline](img/2026Nov10-graduated.cncf.io.png)
[그림 1] **시간대 별 CNCF의 졸업 프로젝트 (2026년 11월 10일 기준)**

졸업 프로젝트 외에도 쿠버네티스를 각 목적에 맞게 사용하기 위해서는 많은 제품들을 이해하고 선택해야 하는데, CNCF 랜드스케이프에 등록된 제품들을 그림으로 보면 다음과 같습니다. 2026년 표준 아키텍처에 넣었던 같은 그림과 비교하면 1년 사이에 그림 속 제품이 926개에서 998개로 늘었고 Agent Substrate, OpenShell 그리고 gVisor처럼 AI 에이전트를 실행하는 데 사용하는 도구들도 새로 CNCF의 샌드박스 단계 프로젝트가 되었습니다.<br> <br>
![2026 cncf landscape](img/2026Nov23-landscape.cncf.io.png)
[그림 2] **CNCF에서 제공하는 제품들 (2026년 11월 23일 기준)**

<br>만약 관리형 쿠버네티스(EKS, AKS, GKE)를 사용한다고 해도 위에 있는 제품들이 이미 그 관리형 쿠버네티스에 내재화되어 있는 경우가 있습니다. 또한 내재화되어 있지 않더라도 오픈 소스를 관리형 쿠버네티스에 직접 적용하는 사례가 많기 때문에 이 제품들을 알고 사용한다면 관리형 쿠버네티스를 이해하는 데에도 도움이 됩니다.<br>
<br>
그런데 제품을 선정하는 기준은 2026년과 일부 달라졌습니다. 앞에서 그림 1의 졸업 프로젝트를 성숙한 프로젝트의 예로 보여 드렸지만 2027년에는 CNCF 프로젝트에 국한하지 않고 그 기술이 지금 시장에 잘 맞는지를 기준으로 선정했습니다. 이를 위해 **사람들의 관심**, **커뮤니티의 관심**, **지속성** 그리고 **성숙도**를 확인했습니다. 사람들의 관심은 관리형 쿠버네티스의 지원과 공개된 도입 사례로, 커뮤니티의 관심은 최근 기여자 수와 그 추세로, 지속성은 라이선스와 관리 주체의 변화로 판단했고 성숙도는 CNCF 졸업 여부, 1.0 버전 이후의 기간, API 단계 그리고 직접 측정한 결과를 근거로 삼았습니다. 또한 국내에 공개된 사례가 있는 제품은 그림에 넣을 때 조금 더 우선으로 고려했습니다. 그 결과 시크릿 관리 칸에는 이런 사례가 있는 볼트를 그대로 두었고 볼트에서 포크한 OpenBao는 해외 도입 사례는 있지만 국내 사례를 찾기 어려워서 그림에 넣지 않고 본문에서 소개했습니다. 반대로 gVisor와 Kata Containers는 국내에 공개된 운영 사례를 찾기 어려웠지만 샌드박스 런타임이 중요해졌다는 앞의 판단에 따라 그림에 넣었습니다.<br>
<br>
물론 2026년 표준 아키텍처와 마찬가지로 여기서 중요한 부분은 만약 이미 잘 사용하고 있는 구성 및 제품들이 있다면, **지금 구성된 제품들이 비즈니스에 맞는 최적의 구성**이라는 것입니다. 또한 이와 같은 이유로 표준이라고 제목을 정하였으나 사실상 현재 시장 상황에 맞는 제품, 즉 트렌드에 가깝다는 것을 밝힙니다. 마지막으로 쿠버네티스를 안정적으로 그리고 편리하게 운영하고자 하는 목적을 달성하기 위해 오픈 소스 외에도 다양한 제품들을 적극적으로 받아들였습니다.<br>
<br>
위와 같은 이유로 각 장에서 소개할 제품들은 쿠버네티스를 시작하는 분들을 위한 가이드 또는 새로운 형태를 구성하고자 할 때 적극적으로 참고할 수 있는 내용이라고 이해해 주시면 좋겠습니다. 일부는 이미 디 팩토(de facto, 사실상 표준)인 경우도 있지만 상황에 따라서는 한국 시장에 맞게 선정한 제품도 있습니다. 예를 들면 헬름, 아르고 CD, 하버, 프로메테우스 그리고 그라파나 등은 선택을 고민할 필요가 없을 수준이지만 그 외에는 비즈니스 성격에 따라 다소 변경될 수도 있습니다. 2027년에 쿠버네티스를 조합하는 방법을 고민하신다면 [2027년 쿠버네티스 표준 아키텍처](k8s/2027-k8s-stnd-arch.ko.pdf)가, AI 워크로드를 위해 나아가야 하는 방향을 고민하신다면 [2027년 AI 표준 아키텍처](ai/2027-ai-stnd-arch.ko.pdf)가 큰 도움이 될 것이라고 생각합니다.<br>

<table>
<tr>
<td colspan="2"><img src="img/2027-ai-k8s-stnd-arch-side-by-side.png" alt="2027 ai and k8s thumbnail" width="970"></td>
</tr>
<tr>
<td width="50%" align="center">[그림 3] <b>2027년 AI 표준 구성</b> (<a href="ai/README.md">설명</a>, <a href="ai/2027-ai-stnd-arch.ko.pdf">pdf 원본</a>)<br>다른 언어: <a href="ai/2027-ai-stnd-arch.en.pdf">English</a>, <a href="ai/2027-ai-stnd-arch.es.pdf">Español</a>, <a href="ai/2027-ai-stnd-arch.zh.pdf">简体中文</a>, <a href="ai/2027-ai-stnd-arch.ja.pdf">日本語</a></td>
<td width="50%" align="center">[그림 4] <b>2027년 쿠버네티스 표준 구성</b> (<a href="k8s/README.md">설명</a>, <a href="k8s/2027-k8s-stnd-arch.ko.pdf">pdf 원본</a>)<br>다른 언어: <a href="k8s/2027-k8s-stnd-arch.en.pdf">English</a>, <a href="k8s/2027-k8s-stnd-arch.es.pdf">Español</a>, <a href="k8s/2027-k8s-stnd-arch.zh.pdf">简体中文</a>, <a href="k8s/2027-k8s-stnd-arch.ja.pdf">日本語</a></td>
</tr>
</table>

부디 이를 통해서 2027년에는 쿠버네티스로의 진입 또는 활성화는 물론이고 쿠버네티스로 **AI 추론 인프라**와 **에이전틱 AI 플랫폼**을 구성하는 일도 더욱더 수월하셨으면 합니다.

참고로 2장의 아래쪽(AI 장은 맨 아래 칸의 가운데, 쿠버네티스 장은 통합 데이터 시각화 도구 칸의 오른쪽 끝)에 있는 CERT CODES 표시와 QR은 리눅스 재단 자격증의 할인 코드를 정리한 페이지로 연결됩니다.

이번 표준 아키텍처에서는 칸이 특히 많이 바뀌었습니다. 어떤 후보들을 살펴봤고 무엇을 어떤 이유로 선정하거나 제외했는지 궁금하시다면 [2027년 쿠버네티스 표준 아키텍처 백브리핑](https://kuberneteslab.dev/ko/blog/2027-k8s-stnd-arch-backbrief/)과 [2027년 AI 표준 아키텍처 백브리핑](https://kuberneteslab.dev/ko/blog/2027-ai-stnd-arch-backbrief/)을 참고하시기 바랍니다.

조 훈, 심근우, 문성주, 이성민 드림

- 조 훈: [GitHub](https://github.com/sysnet4admin), [LinkedIn](https://www.linkedin.com/in/hoonjo/), [YouTube](https://www.youtube.com/@kuberneteslab), [kuberneteslab.dev](https://kuberneteslab.dev/)
- 심근우: [GitHub](https://github.com/gnu-gnu), [LinkedIn](https://www.linkedin.com/in/gnu-shim/)
- 문성주: [GitHub](https://github.com/seongjumoon), [LinkedIn](https://www.linkedin.com/in/seongjuishere/)
- 이성민: [GitHub](https://github.com/sungmincs), [LinkedIn](https://www.linkedin.com/in/sungmincs/)

---

## 표준 아키텍처를 기반으로 작성된 책

<a href="https://product.kyobobook.co.kr/detail/S000221973541">
<img src="https://contents.kyobobook.co.kr/pdt/9791140721351.jpg" width="300">
</a>

### 도서 구입 안내
본 도서는 각 온오프라인 서점에서 만나보실 수 있습니다. (ISBN 979-11-407-2135-1)
- [교보문고](https://product.kyobobook.co.kr/detail/S000221973541)
- [예스24](https://www.yes24.com/product/goods/201050615)
- [알라딘](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=407128509)
