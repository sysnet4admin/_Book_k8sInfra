# 2027년 AI 표준 아키텍처

2027년 표준 아키텍처의 [선정 배경](../README.md)에 이어 AI 장의 구성 요소를 설명합니다. AI 장의 도구들이 이용하는 쿠버네티스 장은 [2027년 쿠버네티스 표준 아키텍처](../k8s/README.md)에서 다룹니다. AI 장을 그리면서 살펴본 후보들과 넣거나 뺀 이유는 [2027년 AI 표준 아키텍처 백브리핑](https://kuberneteslab.dev/ko/blog/2027-ai-stnd-arch-backbrief/)에 따로 정리했습니다.

![2027 ai thumbnail](img/2027-ai-stnd-arch-thumbnail.png)<br>
[그림 1] **2027년 AI 표준 구성** ([pdf 원본](2027-ai-stnd-arch.ko.pdf))

각 항목에 적은 깃허브 스타는 2026년 11월 28일 기준입니다.

<br>

## AI 장 구성 요소 설명

### AI 장을 그린 배경
2026년 표준 아키텍처에서는 DRA(Dynamic Resource Allocation), vLLM, Ray, llm-d, Kueue, kagent 등 AI 워크로드와 관련된 프로젝트들이 매우 빠르게 발전하고 있어서 하나의 방향으로 정리하기 어렵다고 판단했고 추론과 학습 영역에서 표준화된 패턴이 명확해지면 이를 2027년 표준 아키텍처에 반영하겠다고 말씀드렸습니다. 그 뒤 1년 사이에 관련 프로젝트들의 1.0 버전이 연달아 나왔는데, 예를 들면 Agent Sandbox는 2026년 8월 28일, LeaderWorkerSet은 10월 16일, llm-d는 10월 20일, Agent Substrate는 11월 5일 그리고 kagent는 11월 9일에 1.0.0 버전이 릴리스되었습니다. 또한 2025년 12월에는 리눅스 재단 산하에 에이전틱 AI 재단(AAIF, Agentic AI Foundation)이 출범했는데, 이 장에 있는 MCP, A2A, agentgateway, Agent Router 그리고 OpenSandbox도 지금은 이 재단이 호스팅하는 프로젝트입니다.<br>
행사의 트랙 이름에서도 에이전트와 추론의 비중이 커진 것을 확인할 수 있었습니다. KubeCon + CloudNativeCon의 AI 트랙 이름은 Europe 2026, India 2026 그리고 Japan 2026까지 "AI + ML"이었지만 9월의 China 2026에서 "AI + ML + Agentic AI + Data Systems"로 바뀌면서 에이전트가 처음으로 트랙 이름에 포함되었습니다. 이어서 North America 2026에서는 "AI Inference + Agentic"이 되었고 2027년 3월에 열리는 Europe 2027의 발표 모집에서는 "Agentic AI"와 "AI Inference and Infrastructure" 2개의 트랙으로 나누어졌습니다. 이렇게 보면 2026년 한 해 동안 쿠버네티스에서 실행하는 AI 워크로드 중에서는 학습보다 **추론**(inference)과 그 추론을 사용하는 **에이전트**가 더 많은 관심을 받았다고 판단해서 AI 장도 추론과 에이전트를 중심으로 구성했습니다.<br>
<br>
그렇다면 에이전트가 코드와 인프라 구성까지 만들어 주는 상황에서도 쿠버네티스를 기준으로 AI 장을 따로 정리할 필요가 있을까요?<br>
이 질문과 관련해서 인포월드(InfoWorld)에 2026년 11월 17일 게재된 매트 아세이(Matt Asay)의 칼럼 내용에 따르면 인프라를 직접 구성하고 싶지 않은 것과 안정적으로 동작하는 인프라가 필요 없는 것은 서로 다른 이야기라고 합니다. 그리고 기업은 에이전트에게 맡긴 일의 결과까지 책임져야 하므로 에이전트에게는 권한이 제한되고 비용 한도가 있으며 잘못된 배포를 되돌릴 수 있는 플랫폼이 필요하다고 합니다. 같은 칼럼에는 초상은행(China Merchants Bank, 招商銀行을 한자음 그대로 읽은 이름)이 쿠버네티스에 스케줄링, 모니터링, 자동 확장 그리고 데이터 이동 도구를 함께 구성해서 가속기의 평균 사용률을 35%에서 60% 이상으로 높이고 비슷한 모델의 100만 토큰당 추론 비용을 60% 넘게 줄인 사례도 소개되어 있습니다. AI 장의 도구들이 쿠버네티스 장의 구성 요소를 그대로 이용하도록 그린 것도 에이전트와 AI 워크로드에는 안정적으로 동작하는 플랫폼이 필요하다는 같은 판단에서입니다.<br>
<br>
다만 AI 장은 이미 검증이 끝난 도구만 정리한 그림이 아니라 앞으로 1년 동안 많이 사용될 것으로 예상되는 도구까지 함께 정리한 **예측**에 가깝습니다. 그래서 아직 선정하기에는 이르지만 계속 확인해야 하는 도구에는 <img src="img/promising-tag.png" alt="유망" height="18" align="absmiddle"> 표시를 달았고 이렇게 표시한 도구는 매년 다시 살펴보면서 선정하거나 제외할 예정입니다.<br>
<br>
기준 버전도 미리 말씀드리면 쿠버네티스 AI 적합성 프로그램(Kubernetes AI Conformance)은 쿠버네티스 1.37 버전을 기준으로 보았고 2026년 12월 16일에 나올 예정인 쿠버네티스 1.38 버전에 맞춰 달라지는 내용은 아직 확정 전이라 예정으로 적었습니다.

### AI 장을 읽는 방법
AI 장과 쿠버네티스 장은 함께 보도록 그렸습니다. 2장을 펼쳐 놓으면 AI 장이 왼쪽, 쿠버네티스 장이 오른쪽에 오는데, AI 장의 도구들이 쿠버네티스 장의 구성 요소를 이용해서 동작하기 때문에 AI 장을 쿠버네티스 장보다 위에 오는 장으로 보고 서로 마주 보는 쪽 끝에 그 방향을 꺾쇠로 표시했습니다. 그래서 쿠버네티스 장의 맨 위 칸은 AI 장으로 이어지는 칸이고 AI 장의 맨 아래 칸은 쿠버네티스 장으로 이어지는 칸입니다. 이때 이 2개의 칸에는 상대 장의 제목을 굵게 적고 상대 장과의 관계를 그 칸이 있는 장의 입장에서 짧게 덧붙였습니다. 쿠버네티스 장 맨 위 칸에는 AI 장의 제목에 이어 세로 막대 뒤에 "에이전트, 학습 그리고 추론에 기반을 제공"을 적었고 AI 장 맨 아래 칸에는 "AI 에이전트, 학습 그리고 추론에 사용하는" 아래 줄에 쿠버네티스 장의 제목을 넣었습니다. 또한 제목 옆에는 상대 장을 나타내는 아이콘으로 각각 MCP 로고의 마크와 쿠버네티스 아이콘을 두었습니다. 그리고 각 장 자체의 제목은 아래쪽 구석(AI 장은 왼쪽 아래, 쿠버네티스 장은 오른쪽 아래)에 있으니 각 장을 따로 PDF로 받아 보실 때는 이 둘을 구분해서 보시면 됩니다.<br>
<br>
![2027 ai and k8s thumbnail](../img/2027-ai-k8s-stnd-arch-side-by-side.png)<br>
[그림 2] **AI 장(왼쪽)과 쿠버네티스 장(오른쪽)을 펼쳐 놓은 모습**<br>
<br>
AI 장은 위에서 아래로 읽도록 구성했습니다. 맨 위의 "에이전틱 AI 플랫폼" 띠 아래에는 에이전트 연결 규약, 에이전트 신원과 MCP 인가, MCP 서버 운영, 검색과 메모리, 에이전트 실행 환경 그리고 모델 호출과 도구 호출을 함께 처리하는 AI와 에이전트 게이트웨이를 차례로 두었습니다. 그 아래 "AI 추론 인프라" 띠부터는 요청을 받을 모델 서버를 선택하는 추론 라우팅에서 시작해서 추론 서빙, 추론 엔진 그리고 모델 저장과 적재 순서로 내려갑니다. 왼쪽에는 모델을 만드는 학습과 MLOps를 세로로 배치했고 맨 아래 칸 바로 위에는 LLM 호출과 에이전트의 실행 과정을 기록하는 LLM과 에이전트 관측가능성을 가로로 놓았습니다. 각 띠의 이름 뒤에 있는 아래 방향 꺾쇠는 그 아래 칸들이 그 띠에 속한다는 표시입니다. 여기에 맨 아래 칸의 쿠버네티스 아이콘 뒤에 있는 꺾쇠까지 이어서 보면 에이전틱 AI 플랫폼에서 AI 추론 인프라를 거쳐 쿠버네티스 장으로 내려가는 순서가 됩니다. 그리고 칸의 크기는 중요도에 맞추어 그렸는데, AI 추론 인프라에서는 학습과 MLOps, 추론 서빙 그리고 추론 엔진에 자리를 더 주었습니다.<br>
<br>
그림에서 칸 안에 로고만 있는 도구는 이번에 선정한 도구이고 이와 함께 3가지 표시를 사용했습니다.

**첫 번째는 <img src="img/promising-tag.png" alt="유망" height="18" align="absmiddle"> 표시**로, 앞에서 말씀드린 것처럼 계속 확인할 도구에 탁한 자주색 태그를 달았습니다. 칸 이름이나 안쪽 칸 이름 옆에 태그가 있으면 그 칸의 AI 도구가 모두 여기에 해당하고 흰 테두리의 작은 칸 안에 태그가 있으면 그 도구만 해당하는데, 이때는 그 도구를 같은 칸에서 선정한 도구보다 뒤에 두었습니다. 다만 칸 이름 옆의 태그는 같은 칸에 함께 그린 쿠버네티스 장의 도구(검색과 메모리 칸의 오픈서치, 패키징과 보관 칸의 하버 그리고 LLM과 에이전트 관측가능성 칸의 프로메테우스, 오픈텔레메트리, DCGM Exporter)에는 적용되지 않습니다. 이 글에서도 그림의 태그와 같은 뜻으로 각 절의 제목과 도구 이름 옆에 "유망"을 붙였습니다.

**두 번째는 쿠버네티스 장의 칸을 이용한다는 표시**로, AI 워크로드가 쿠버네티스 장에 있는 구성 요소를 그대로 사용하는 경우에는 AI 장에 같은 도구를 다시 그리지 않고 점선 상자로 그렸습니다. 이 글에서는 이런 상자를 연결부라고 부르겠습니다. 연결부에는 쿠버네티스 아이콘에 바로가기 표시를 얹은 <img src="img/port-icon.png" alt="연결부 아이콘" height="20" align="absmiddle"> 아이콘을 두었는데, 바로가기처럼 이 상자가 가리키는 실제 구성 요소가 쿠버네티스 장에 있다는 뜻입니다. 그리고 윗줄에는 쿠버네티스 장의 칸 이름을, 아랫줄에는 그 칸의 도구를 적었으며 각 변의 가운데에 있는 작은 삼각형은 다른 장의 칸으로 이어진다는 뜻으로 넣었습니다. 다만 자리가 좁은 2곳에는 칸 이름을 줄여서 적었는데, 패키징과 보관 칸의 "레지스트리"는 쿠버네티스 장의 컨테이너 레지스트리 칸을, LLM과 에이전트 관측가능성 칸의 "관측가능성"은 관측가능성 파이프라인 칸을 가리킵니다.

**세 번째는 쿠버네티스 장의 칸을 확장한다는 표시**로, AI 장의 도구가 쿠버네티스 장의 구성 요소에 기능을 더해서 동작하는 경우에는 점선 대신 일점쇄선으로 연결부를 그렸습니다. 지금은 추론 라우팅 칸 1곳에만 있는데, 쿠버네티스 장의 Gateway API 구현체가 Gateway API Inference Extension을 지원해야 동작하므로 연결부 안에 그 조건을 <img src="img/gaie-icon.png" alt="Gateway API Inference Extension 아이콘" height="20" align="absmiddle"> 로고로 함께 넣었습니다.

### 에이전트 연결 규약
에이전트가 외부의 도구를 사용하거나 다른 에이전트에 일을 넘길 때 어떤 형식으로 요청하고 응답할지를 정한 규약입니다. 이 규약을 구현한 게이트웨이, 서버 운영 도구 그리고 서버는 하는 일이 서로 다르기 때문에 이 칸에는 규약만 두고 구현체는 역할에 맞는 다른 칸에 두었습니다.

**[MCP(Model Context Protocol)](https://modelcontextprotocol.io) : 에이전트와 도구 사이의 규약, 명세 버전: 2026-07-28, 라이선스: MIT(Apache License 2.0으로 전환 중) <br>**
MCP는 에이전트(호스트)가 도구, 리소스 그리고 프롬프트를 제공하는 서버를 JSON-RPC 형식으로 호출하도록 정한 규약입니다. 지금 에이전트에 도구를 연결하는 방식으로 널리 사용되고 있으며 공식 SDK 10종 중에서 7종이 1.0 이상의 버전이고 npm에서 SDK를 내려받는 횟수도 CI에서 설치하는 경우까지 포함해 한 달에 3억 회를 넘습니다. 관리형 쿠버네티스에서도 GKE는 원격 MCP 서버를, EKS는 미리 보기 단계의 EKS MCP Server를 제공하고 OpenShift는 5.0 버전에서 MCP 서버를 정식으로 제공하기 시작했습니다.<br>
특히 2026년 7월 28일 명세에서는 세션과 `initialize` 단계가 제거되는 큰 변화가 있었습니다. 이제는 처리에 필요한 정보가 요청 하나에 모두 담기므로 어느 서버 인스턴스가 받아도 그 요청을 처리할 수 있습니다. 그래서 MCP 서버도 쿠버네티스의 파드처럼 스티키 세션 없이 복제본을 늘리거나 교체하면서 운영할 수 있게 되었습니다. 대신 기존 명세와는 호환되지 않는 부분이 생겼는데, 이 변화의 배경과 운영에 주는 의미는 [요즘IT에 기고한 글](https://yozm.wishket.com/magazine/detail/3893/)과 [ETRI 오픈소스 테크데이 2026 발표](https://github.com/sysnet4admin/talks/tree/main/ETRI-OST/2026-TechDay)에서 자세히 다뤘습니다. 또한 같은 명세에서 Roots, Sampling, Logging 그리고 HTTP+SSE 전송은 더 이상 사용을 권고하지 않는 상태(deprecated)가 되었는데, MCP의 기능 수명 주기 정책에 따라 이런 기능은 최소 12개월 동안 명세에서 제거되지 않습니다. MCP 프로젝트는 다음 명세를 2027년 3월 30일에 공개하는 것을 목표로 하고 있고 그 뒤로는 매년 3월과 9월에 새 명세를 공개할 계획입니다. 따라서 MCP를 도입할 때는 사용하는 SDK와 서버가 어느 명세 버전을 지원하는지 확인하시는 게 좋을 것 같습니다.

**[A2A(Agent2Agent)](https://github.com/a2aproject/A2A) <kbd>유망</kbd> : 에이전트와 에이전트 사이의 규약, 깃허브스타: 26.7k, 라이선스: Apache License 2.0 <br>**
A2A는 에이전트 카드(Agent Card)로 상대 에이전트가 무엇을 할 수 있는지 확인하고 태스크 단위로 일을 넘기는 규약입니다. 규약 자체는 2026년 3월 12일에 1.0.0 버전이 릴리스되었고 관리형 서비스에서도 Google Cloud의 Agent Registry는 GKE에서 정해진 레이블과 애너테이션을 단 에이전트를 에이전트 카드로 자동 등록하며 AWS의 Agent Registry도 에이전트 카드를 저장할 수 있습니다. 하지만 회사가 직접 밝힌 쿠버네티스 환경의 운영 사례는 아직 찾기 어렵고 0.3 버전과 1.0 버전이 함께 사용되고 있어서 MCP와 같은 칸에 두되 선정하지 않고 계속 지켜보기로 했습니다.

### 에이전트 신원과 MCP 인가
에이전트가 다른 서비스를 호출할 때는 그 요청이 어느 에이전트에서 왔는지 증명하는 신원이 필요하고 증명된 에이전트가 어떤 도구까지 사용할 수 있는지 정하는 인가도 필요합니다. 특히 사람의 계정을 에이전트에 그대로 넘기면 권한이 필요 이상으로 넓어지기 때문에 수명이 짧은 워크로드 신원을 발급하고 MCP 서버에 접근할 때는 별도로 인가를 받는 구성을 함께 갖춰야 합니다.

**[SPIFFE](https://github.com/spiffe/spiffe) / [SPIRE](https://github.com/spiffe/spire) : 워크로드 신원 규격과 구현체, 깃허브스타: 1.9k(SPIFFE), 2.6k(SPIRE), 라이선스: Apache License 2.0 <br>**
SPIFFE는 워크로드의 신원을 표현하는 규격이고 SPIRE는 워크로드를 검증한 뒤 수명이 짧은 인증서나 토큰(SVID, SPIFFE Verifiable Identity Document)을 발급하는 구현체입니다. 에이전트 신원에서도 SPIFFE 형식을 기준으로 삼는 경우가 늘고 있는데, 예를 들어 GKE의 Agent Identity(미리 보기)는 SPIFFE 형식의 ID를 사용하고 앤트로픽(Anthropic)도 워크로드 아이덴티티 문서에서 OIDC 호환 JWT-SVID를 발급하는 SPIFFE 구현체라면 연동할 수 있다고 안내하고 있습니다. 그리고 구현체인 SPIRE는 2021년 7월 8일에 1.0 버전이 나온 뒤 꾸준히 관리되고 있고 OpenShift도 SPIRE를 기반으로 한 zero trust workload identity manager를 2026년 1월부터 정식으로 제공하고 있습니다. 에이전트 용도로 SPIRE를 운영한다고 공개한 사례는 아직 찾지 못했지만 쿠버네티스에서 워크로드 신원을 발급하는 구현체로 오래 사용되어 왔기 때문에 규격인 SPIFFE와 함께 선정했습니다.

**클러스터 인증 및 인가: 쿠버네티스 장의 클러스터 인증 및 인가(키클락)를 이용 <br>**
MCP 명세는 인가를 선택 사항으로 두고 인가를 사용할 때는 OAuth 2.1을 기반으로 하도록 정했는데, 키클락(Keycloak)은 26.4 버전부터 MCP의 인가 서버로 사용할 수 있는 기능을 추가하고 있어서 쿠버네티스 장에 있는 것을 그대로 이용하도록 연결부로 그렸습니다. 다만 키클락 문서의 MCP 가이드에 있는 적합성 표에서 지원한다고 표시된 것은 2025-03-26 명세뿐이고 그 뒤의 명세에 필요한 기능은 아직 실험이나 미리 보기 단계이므로 MCP 용도로 사용할 때는 지원하는 명세 버전을 확인하시기 바랍니다.

### MCP 서버 운영 <kbd>유망</kbd>
에이전트가 사용하는 MCP 서버가 늘어나면 서버마다 누가 어떻게 실행하고 어떤 권한을 주는지 관리하는 일이 필요해집니다. 그래서 이 칸에는 MCP 서버를 쿠버네티스에서 격리된 컨테이너로 실행하고 목록을 관리하는 도구를 두었습니다.

**[ToolHive](https://github.com/stacklok/toolhive) : MCP 서버 실행 및 관리, 깃허브스타: 2.4k, 라이선스: Apache License 2.0 <br>**
ToolHive는 MCP 서버를 격리된 컨테이너로 실행하는 오퍼레이터, 여러 MCP 서버를 하나로 묶어 제공하는 가상 MCP(vMCP) 게이트웨이 그리고 레지스트리를 함께 제공합니다. 쿠버네티스에서는 CRD(Custom Resource Definition)로 MCP 서버를 선언해서 관리합니다. 지원 현황을 보면 레드햇(Red Hat)은 개발자 블로그에서 OpenShift에 배포하는 방법을 소개했고 스택록(Stacklok)은 상용 버전인 Stacklok Enterprise도 제공하고 있습니다. 하지만 아직 1.0 버전 이전(v0.70.1)이고 2026년에만 호환되지 않는 변경이 포함된 릴리스가 17번 있었기 때문에 버전을 올릴 때마다 릴리스 노트를 확인해야 합니다. 이런 이유로 이 칸에는 유망 표시를 달았습니다.<br>
참고로 kmcp, Dapr 그리고 쿠버네티스 SIG(Special Interest Group) Apps의 [MCP Lifecycle Operator](https://github.com/kubernetes-sigs/mcp-lifecycle-operator)도 ToolHive와 같은 `MCPServer`라는 이름으로 서로 다른 API의 리소스를 정의하고 있으니 알아 두시면 좋을 것 같습니다.<br>
한편 장애 알림을 받으면 메트릭, 로그 그리고 이벤트를 확인해서 원인과 조치를 제안하는 운영 에이전트(AIOps)는 이번 그림에 넣지 않았습니다. 그래도 오픈 소스 도구를 찾으신다면 [K8sGPT](https://github.com/k8sgpt-ai/k8sgpt) 그리고 AKS의 Agentic CLI(미리 보기)가 기반으로 사용하는 [HolmesGPT](https://github.com/HolmesGPT/holmesgpt)를 참고하시면 됩니다. 운영 에이전트 그리고 에이전트 프레임워크인 kagent를 그림에 넣지 않은 이유는 [2027년 AI 표준 아키텍처 백브리핑](https://kuberneteslab.dev/ko/blog/2027-ai-stnd-arch-backbrief/)에 정리했습니다.

### 검색과 메모리 <kbd>유망</kbd>
에이전트가 문서를 검색해서 답변에 활용하는 RAG(Retrieval-Augmented Generation, 검색 증강 생성)와 이전 대화나 작업 내용을 기억하는 에이전트 메모리는 모두 임베딩을 저장하고 검색하는 저장소가 필요합니다. 그런데 에이전트 메모리만을 위한 오픈 소스 서버는 2025년 이후 커뮤니티 버전이 중단되거나 더 이상 사용을 권고하지 않는 상태가 된 경우가 있어서 메모리를 별도의 칸으로 나누지 않고 벡터 데이터베이스와 같은 칸에 넣었습니다. 그리고 이 칸의 도구들은 사용자 층이 두껍지만 AI 워크로드에서 어떤 제품을 기준으로 삼을지는 아직 판단하기 이르다고 보고 칸 이름 옆에 유망 표시를 달았습니다.

**[pgvector](https://github.com/pgvector/pgvector) : PostgreSQL 벡터 검색 확장, 깃허브스타: 23.9k, 라이선스: PostgreSQL License <br>**
pgvector는 PostgreSQL에서 벡터를 저장하고 검색할 수 있도록 해 주는 확장입니다. 이미 PostgreSQL을 운영하고 있다면 별도의 데이터베이스를 더하지 않고 벡터 검색을 시작할 수 있습니다. 또한 AWS, Azure 그리고 Google Cloud의 관리형 PostgreSQL이 모두 pgvector를 지원하고 있으며 이 칸의 도구 중에서 사용자 층도 가장 두껍습니다. 쿠버네티스에서는 CloudNativePG 같은 PostgreSQL 오퍼레이터와 함께 사용할 수 있는데, CloudNativePG의 standard 이미지에는 pgvector가 이미 들어 있으며 standard 이미지 대신 이미지 볼륨으로 확장을 연결하는 경우에는 PostgreSQL 18, 쿠버네티스 1.35 그리고 컨테이너디(containerd) 2.1 이상이 필요합니다. 다만 pgvector 자체는 아직 0.x 버전(v0.8.x)이고 최근 90일 동안 기여자가 1명이었습니다. 참고로 pgvector는 자체 로고가 없어서 그림에는 PostgreSQL 로고와 함께 이름을 적었습니다.

**[Milvus](https://github.com/milvus-io/milvus) : 벡터 데이터베이스, 깃허브스타: 46.8k, 라이선스: Apache License 2.0 <br>**
Milvus는 대규모 임베딩을 저장하고 검색하는 분산 벡터 데이터베이스입니다. 2021년 3월 10일에 1.0 버전이 나온 뒤 현재 3.x 버전까지 이어지고 있고 이번에 살펴본 전용 벡터 데이터베이스 가운데 무료로 사용할 수 있는 공식 오퍼레이터를 제공하는 것은 Milvus뿐이라서 쿠버네티스에서 직접 운영하기가 비교적 수월합니다. 또한 AWS의 AI on EKS 가이드에서도 에이전트 메모리 저장소로 Milvus를 사용하고 있습니다. 그리고 2.6 버전부터는 Pulsar나 Kafka 같은 메시지 큐 대신 Milvus가 직접 만든 Woodpecker로 미리 쓰기 로그(WAL, Write-Ahead Log)를 처리할 수 있어서 이전보다 구성 요소가 줄었습니다. 하지만 메타데이터를 저장하는 etcd와 데이터를 담는 MinIO 같은 객체 저장소는 여전히 함께 운영해야 하므로 작은 규모에서는 pgvector가 더 간편할 수 있습니다.

**로그: 쿠버네티스 장의 로그(오픈서치)를 이용 <br>**
쿠버네티스 장에서 로그 저장소로 선정한 오픈서치(OpenSearch)는 벡터 검색도 지원하기 때문에 같은 오퍼레이터로 RAG 검색이나 에이전트 메모리를 위한 저장소를 함께 운영할 수 있습니다. 다만 로그를 저장하는 클러스터를 함께 사용할지 아니면 따로 구성할지는 검색 부하의 성격을 보고 판단하시는 게 좋을 것 같습니다.<br>
검색과 메모리 칸에 그리지 않은 Redis나 Valkey는 아래에서 설명할 LiteLLM과 Langfuse가 이미 의존성으로 사용하고 있어서 AI 장의 게이트웨이나 관측가능성 도구를 설치하면 함께 운영하게 됩니다. 이때 Redis는 8 버전부터 RSALv2, SSPLv1 그리고 AGPLv3 가운데 하나의 라이선스를 선택해야 하고 Redis의 쿠버네티스 오퍼레이터는 상용 제품입니다. 그리고 Redis에서 포크한 Valkey는 쿠버네티스 오퍼레이터가 아직 운영 환경에서 사용할 단계가 아니라고 저장소에 적혀 있으니 참고하시기 바랍니다. Redis를 이 칸의 벡터 데이터베이스로 선정하지 않은 이유와 Qdrant, Chroma, Weaviate 그리고 Mem0를 그림에 넣지 않은 이유는 [백브리핑](https://kuberneteslab.dev/ko/blog/2027-ai-stnd-arch-backbrief/)에서 하나씩 설명했습니다.

### 에이전트 실행 환경
에이전트는 모델이 만든 코드나 명령을 실제로 실행하는 경우가 많기 때문에 그 실행이 클러스터의 다른 워크로드에 영향을 주지 않도록 격리된 환경이 필요합니다. 이 영역은 거의 모든 클라우드와 벤더가 제품을 내놓고 있는 **격전지**이고 같은 "샌드박스"라는 이름을 사용해도 하는 일이 서로 달라서 이 칸은 다음 5가지로 나누어 구성했습니다.

- 고밀도 에이전트 런타임: 많은 에이전트 세션을 적은 수의 파드에 번갈아 배치하고 대기 중인 세션은 저장해 두는 방식
- 코드 실행 샌드박스: 에이전트가 만든 코드를 API로 받아서 실행해 주는 플랫폼
- 행동 제한: 에이전트가 실행 중에 접근할 수 있는 파일, 네트워크 그리고 명령을 정책으로 제한하는 도구
- 샌드박스 수명 관리: 에이전트마다 격리된 파드를 1개씩 만들고 그 수명을 관리하는 쿠버네티스 API
- 샌드박스 런타임: 파드를 실제로 격리하는 런타임으로, 쿠버네티스 장의 칸을 이용

그림에서는 코드 실행 샌드박스와 행동 제한이 샌드박스 수명 관리를 이용하고 샌드박스 수명 관리는 다시 샌드박스 런타임을 이용하는 관계라서 이 3단계를 오른쪽에 층으로 쌓고 양방향 화살표로 연결했습니다. 반면에 고밀도 에이전트 런타임은 이 층들과 따로 동작하기 때문에 왼쪽에 별도의 칸으로 두었습니다.

**[Agent Substrate](https://github.com/agent-substrate/substrate) : 고밀도 에이전트 런타임, 깃허브스타: 8.5k, 라이선스: Apache License 2.0 <br>**
Agent Substrate는 에이전트 세션(액터)을 워커 파드 몇 개에 번갈아 배치하고 대기 중인 액터는 스냅샷으로 저장해서 자원을 반납하도록 설계된 프로젝트입니다. 에이전트가 모델의 응답이나 사람의 입력을 기다리는 동안에도 파드를 계속 유지하면 그만큼 자원이 낭비되기 때문에 이렇게 기다리는 에이전트를 관리하는 데 초점을 둔 것으로 보입니다. 그리고 2026년 11월 5일에 1.0.0 버전이 나왔고 kagent도 1.0부터 Agent Substrate로 에이전트를 실행합니다. 특히 GKE Standard 1.37 이상에서는 2026년 11월 9일부터 정식으로 제공되고 있어서 선정했습니다. 또한 Agent Substrate는 워커 파드 안에서 gVisor(`runsc`)나 Kata Containers의 게스트를 직접 실행하는데, 쿠버네티스 장의 샌드박스 런타임과 어떻게 다른지는 아래에서 다시 설명하겠습니다. Kata Containers의 microVM을 사용하려면 노드에 `/dev/kvm`이 있어야 합니다. 다만 저장소를 2026년 5월에 만든 프로젝트이고 커밋의 약 77%를 구글(Google) 소속 기여자가 작성하고 있으며 API 서버와 PostgreSQL을 따로 운영해야 한다는 점은 고려하시기 바랍니다. 참고로 이 글에서 회사별 커밋 비중은 커밋 작성자의 이메일 도메인과 GitHub 프로필에 적힌 소속으로 나누어 추정한 값입니다.

**[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) <kbd>유망</kbd> : 코드 실행 샌드박스, 깃허브스타: 18k, 라이선스: Apache License 2.0 <br>**
OpenSandbox는 에이전트가 만든 코드를 API로 받아서 격리된 환경에서 실행해 주는 플랫폼이며 최근 90일 동안 기여자가 131명으로 이 칸의 프로젝트 중에서 가장 많습니다. 하지만 이 분야에서는 코드 실행 샌드박스 서비스인 E2B의 API를 따르는 제품이 여럿 있는데 OpenSandbox는 자체 API 명세를 사용하고 E2B 호환 기능은 선택 기능으로 제안되어 있으며 그 제안도 아직 초안 단계입니다. 또한 관리형 쿠버네티스의 지원이나 공개된 운영 사례는 아직 찾지 못했고 CRD가 v1alpha1이며 1.1과 1.2 버전에서 연달아 호환되지 않는 변경이 있었기 때문에 그림에는 넣되 선정은 하지 않았습니다.

**[OpenShell](https://github.com/ai-openshell/openshell) <kbd>유망</kbd> : 행동 제한, 깃허브스타: 22k, 라이선스: Apache License 2.0 <br>**
OpenShell은 엔비디아(NVIDIA)가 공개한 도구로, 에이전트가 실행 중에 접근할 수 있는 파일, 네트워크 그리고 명령을 정책으로 정하고 그 범위를 벗어나는 동작을 차단합니다. 2026년 9월에 CNCF의 성숙도 단계 가운데 첫 단계인 샌드박스 프로젝트로 받아들여진 뒤 저장소 위치도 ai-openshell 조직으로 바뀌었고 OpenShift AI 3.5에서는 개발자 미리 보기로 제공되고 있습니다. 하지만 아직 0.x 버전(v0.1.10)이고 엔비디아가 커밋의 약 64%를 차지하고 있습니다. 게다가 Landlock 기반의 기본 보호 설정을 반드시 적용하는 구조라서 쿠버네티스 장의 gVisor 런타임에서는 시작하지 못한다는 외부 측정 결과가 2건 있습니다. 이런 점들 때문에 OpenShell에는 유망 표시를 달았습니다. 특히 쿠버네티스 장의 샌드박스 런타임과 함께 사용하신다면 미리 확인해 보시는 게 좋겠습니다.

**[Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) : 샌드박스 수명 관리, 깃허브스타: 4.8k, 라이선스: Apache License 2.0 <br>**
Agent Sandbox는 쿠버네티스 SIG Apps의 프로젝트로, 에이전트마다 격리된 파드를 1개씩 만들고 미리 준비해 둔 샌드박스를 빠르게 배정하거나 사용이 끝난 샌드박스를 정리하는 일을 쿠버네티스 API로 관리합니다. 2026년 8월 28일에 1.0.0 버전이 나왔고 관리형 쿠버네티스 중에서는 GKE가 GKE Agent Sandbox라는 이름으로 정식 제공하고 있으며 AWS의 AI on EKS 가이드와 OpenShift(기술 미리 보기)도 Agent Sandbox를 사용하고 있습니다. 앞에서 설명한 OpenSandbox와 OpenShell도 Agent Sandbox의 Sandbox API를 사용하고 있습니다. 그리고 커밋을 가장 많이 낸 구글의 비중도 약 33%로 이 칸의 프로젝트 중에서 한 회사의 비중이 가장 낮아서 여러 회사가 함께 개발하고 있다고 볼 수 있습니다. 하지만 API가 아직 v1beta1이고 v0.5.0과 v1.0.0에서 호환되지 않는 변경이 있었으므로 버전을 올릴 때는 릴리스 노트를 확인하셔야 합니다.

**샌드박스 런타임: 쿠버네티스 장의 샌드박스 런타임(gVisor, Kata Containers)을 이용 <br>**
샌드박스 파드를 실제로 격리하는 것은 gVisor나 Kata Containers 같은 런타임인데, AI 워크로드가 아니어도 사용하는 런타임이라서 쿠버네티스 장에 샌드박스 런타임 칸으로 두었습니다. GKE(`gvisor`, `microvm`), AKS(`kata-vm-isolation`) 그리고 OpenShift(`kata`)도 모두 런타임클래스(RuntimeClass) 이름으로 이 런타임들을 제공하고 있습니다. 에이전트 샌드박스가 gVisor나 Kata Containers를 사용하는 방법은 2가지로 나누어 볼 수 있습니다.

**첫 번째는 Agent Sandbox를 거치는 방법**으로, OpenSandbox의 Agent Sandbox 프로바이더나 OpenShell의 쿠버네티스 드라이버가 Agent Sandbox의 Sandbox 리소스를 만들면 그 리소스에 지정한 `runtimeClassName`에 따라 노드에 설치된 gVisor나 Kata Containers로 파드가 실행됩니다. 이때 사용하는 런타임이 바로 쿠버네티스 장의 샌드박스 런타임입니다.

**두 번째는 Agent Substrate의 방법**으로, WorkerPool에 지정한 샌드박스 클래스에 따라 일반 파드로 실행되는 워커 안에서 `runsc`나 Kata 게스트를 직접 실행하기 때문에 쿠버네티스 장의 샌드박스 런타임을 거치지 않습니다.

그래서 그림에서는 샌드박스 런타임을 오른쪽 층의 맨 아래에만 연결하고 고밀도 에이전트 런타임과는 연결하지 않았습니다. 그리고 쿠버네티스 AI 적합성 프로그램에서도 1.38 버전부터 워크로드 샌드박스 항목(`workload_sandboxing`)을 필수(MUST)로 바꿀 예정이므로 쿠버네티스 장의 샌드박스 런타임 설명도 함께 참고하시기 바랍니다.

### AI와 에이전트 게이트웨이 <kbd>유망</kbd>
에이전트는 모델을 호출하는 동시에 MCP로 도구를 호출하고 A2A로 다른 에이전트를 호출하는데, 이 요청들을 한곳에서 처리하는 게이트웨이에서는 사용자별 키 발급, 토큰 사용량 제한, 예산 관리, 여러 모델 제공자 사이의 라우팅 그리고 가드레일을 한 번에 적용할 수 있습니다. 그래서 에이전틱 AI 플랫폼 칸들의 맨 아래, AI 추론 인프라 띠 바로 위에 게이트웨이를 두었습니다. Europe 2027의 발표 모집에서도 에이전트 쪽 트랙과 추론 쪽 트랙의 설명에 모두 AI 게이트웨이가 들어 있었습니다.<br>
그런데 이 칸도 에이전트 실행 환경과 마찬가지로 여러 제품이 경쟁하고 있는 격전지입니다. 우선 쿠버네티스에는 아직 AI 게이트웨이를 위한 표준 API가 없고 관리형 쿠버네티스도 GKE는 Apigee, AKS는 API Management, OpenShift는 MaaS(Models as a Service)처럼 각자 다른 제품으로 이 기능을 제공하고 있습니다. 또한 1년 사이 Envoy AI Gateway는 이름을 Agent Router로 바꾸면서 에이전틱 AI 재단(AAIF)의 프로젝트가 되었고 kgateway의 AI 기능이 agentgateway로 이관되는 등 후보들의 상황도 계속 바뀌고 있습니다. 그래서 이 칸에는 후보 중에서 성격이 서로 다른 4개 제품을 그렸으며 4개 모두 아직은 선정하지 않은 상태입니다. 여러 회사가 에이전트의 연결 지점에 이렇게 제품을 내놓는 이유와 쿠버네티스에서 인그레스가 Gateway API로 정리되기까지 걸린 시간에 비추어 본 이 칸의 앞날은 [요즘IT에 기고한 글](https://yozm.wishket.com/magazine/detail/3999/)에서 자세히 다뤘습니다.

**[agentgateway](https://github.com/agentgateway/agentgateway) : 쿠버네티스 네이티브 AI와 에이전트 게이트웨이, 깃허브스타: 6.5k, 라이선스: Apache License 2.0 <br>**
agentgateway는 Rust로 작성된 데이터 플레인과 Gateway API 컨트롤러로 구성되어 있으며 하나의 게이트웨이에서 LLM 제공자 프록시(가상 키, 토큰 제한, 예산), 추론 라우팅(InferencePool) 그리고 MCP와 A2A 프록시를 함께 처리합니다. 성숙도를 보면 2026년 3월 16일에 1.0 버전이 나왔고 Gateway API Inference Extension 1.6 버전의 적합성 시험을 모두 통과했으며 노르웨이의 금융 그룹 DNB와 아이플라이텍(iFLYTEK)이 프로젝트 블로그에서 사용 사례를 공개했습니다. 하지만 솔로아이오(Solo.io)의 커밋 비중이 약 69%이고 자체 CRD가 모두 v1alpha1이며 2026년에 보안 권고가 7건(그중 5건이 MCP 관련) 나왔다는 점은 참고하시기 바랍니다.

**[Agent Router](https://github.com/theagentrouter/agent-router) : Envoy Gateway 기반 AI 게이트웨이, 깃허브스타: 2.5k, 라이선스: Apache License 2.0 <br>**
Agent Router는 테트레이트(Tetrate)와 블룸버그(Bloomberg)가 Envoy AI Gateway라는 이름으로 시작한 프로젝트로, Envoy Gateway와 함께 설치해서 여러 모델 제공자의 API를 하나로 묶고 토큰 사용량 제한, InferencePool 백엔드 그리고 MCP 프록시 기능을 제공합니다. 2026년 6월 23일에 1.0 버전이 나온 뒤 메인테이너들은 심각한 보안 문제를 수정해야 하는 경우가 아니면 v1beta1 CRD를 1.x 버전 동안 호환되지 않게 바꾸지 않겠다고 밝혔습니다. 개발도 과반을 차지하는 회사 없이 진행되고 있고 테트레이트가 상용 지원을 제공합니다. 그리고 블룸버그의 발표 설명과 테트레이트의 보도자료에 따르면 블룸버그가 운영 환경에서 사용하고 있다고 합니다. 하지만 2026년에 나온 보안 권고가 24건으로 많은 편이었고 9월 9일에 이름과 관리 주체가 바뀐 지 얼마 되지 않아 API 그룹에는 아직 이전 이름이 남아 있습니다.

**[LiteLLM](https://github.com/BerriAI/litellm) : 애플리케이션 계층 LLM 프록시, 깃허브스타: 64.1k, 라이선스: MIT(엔터프라이즈 기능 제외) <br>**
LiteLLM은 100개가 넘는 모델 제공자의 API를 OpenAI 형식으로 통일해서 호출할 수 있게 해 주는 SDK이자 프록시이며 가상 키, 예산, 요청 수 제한 그리고 가드레일 기능이 있습니다. 쿠버네티스 API는 없지만 사용자 층이 두껍고 AWS는 ECS와 EKS에서 LiteLLM을 실행하는 샘플 가이드를 공개했으며 OpenShift AI 3.4에도 참조 연동이 있습니다. 그러나 5명을 넘는 사용자의 SSO(Single Sign-On), 감사 로그 그리고 RBAC 같은 기능은 상용 라이선스 키가 필요하고 2026년에는 보안 권고가 30건(심각 5건) 나왔으며 3월과 10월에 공급망 보안 사고가 있었습니다. 특히 10월에는 악성 코드가 포함된 버전이 PyPI에 올라갔을 뿐 아니라 Docker Hub와 GHCR의 `latest` 같은 이미지 태그도 약 2시간 반 동안 악성 이미지를 가리킨 적이 있기 때문에 사용한다면 이미지와 패키지 버전을 고정해서 관리하시는 게 좋을 것 같습니다.

**[NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) : 가드레일, 깃허브스타: 7.6k, 라이선스: Apache License 2.0 <br>**
NeMo Guardrails는 모델의 입력과 출력, 대화 흐름 그리고 도구 호출에 규칙(rail)을 적용해서 허용하지 않은 응답이나 동작을 걸러 내는 엔비디아의 도구입니다. GKE의 Inference Gateway 문서에는 안전 검사용으로 함께 사용할 수 있다고 적혀 있으며 OpenShift AI에서도 제공됩니다. 다만 관리형 쿠버네티스에서는 가드레일을 게이트웨이나 클라우드의 안전 검사 서비스에서 직접 적용하는 경우가 더 많고 NeMo Guardrails는 아직 1.0 버전 이전(v0.25.0)이며 최근 1년 동안 호환되지 않는 변경이 18건 있었습니다. 참고로 NeMo Guardrails는 자체 로고가 없어서 그림에는 엔비디아 로고 옆에 이름을 적었고 게이트웨이가 아니라 가드레일 라이브러리라는 점을 나타내려고 이름 위에 "가드레일"이라고 작게 적었습니다.

### 추론 라우팅
일반적인 로드밸런서는 요청을 파드에 균등하게 나누어 보내지만 LLM 요청은 길이가 서로 다르고 같은 앞부분(프롬프트)을 이미 계산해 둔 KV 캐시가 특정 파드에만 있는 경우가 많습니다. 그래서 요청마다 각 모델 서버의 대기열과 KV 캐시 상태를 보고 보낼 파드를 선택하는 라우팅이 필요하며 쿠버네티스 SIG Network는 이를 Gateway API의 확장으로 만들었습니다. 그림에서는 요청이 지나가는 순서에 맞추어 쿠버네티스 장의 Gateway API 구현체를 확장하는 연결부를 왼쪽에, llm-d Router를 그 오른쪽에 두었습니다.

**[Gateway API Inference Extension(GAIE)](https://github.com/kubernetes-sigs/gateway-api-inference-extension) : 쿠버네티스 장의 Gateway API 구현체를 확장, 깃허브스타: 808, 라이선스: Apache License 2.0 <br>**
GAIE는 모델 서버 파드의 묶음을 나타내는 InferencePool, 요청마다 어느 파드로 보낼지를 게이트웨이가 EPP(Endpoint Picker)에 확인하는 규약 그리고 적합성 시험으로 구성되어 있습니다. InferencePool은 2025년 9월 9일 v1.0.0부터 `inference.networking.k8s.io/v1`으로 정해졌고 GKE Inference Gateway가 2025년 9월 11일에 정식으로 제공된 뒤 AKS(미리 보기), SageMaker HyperPod 그리고 OpenShift AI도 이를 기반으로 추론 라우팅을 제공하고 있습니다. GAIE는 쿠버네티스 장의 Gateway API 구현체에 기능을 더하는 형태라서 이 연결부는 일점쇄선의 확장 연결부로 그렸고 Gateway API 구현체가 GAIE를 지원해야 한다는 조건을 연결부 안에 GAIE 로고로 표시했습니다. 이 조건을 기준으로 보면 쿠버네티스 장에서 선정한 2개의 구현체 중에서 이스티오(Istio)는 GAIE 1.5 버전의 적합성 시험을 통과했고 실리움(Cilium)은 1.21 사전 릴리스에서 베타로 지원하고 있으므로, 실리움을 Gateway API 구현체로 사용하고 있다면 지원 단계를 확인한 뒤에 적용하시기 바랍니다.

**[llm-d Router](https://github.com/llm-d/llm-d-router) : EPP 구현체, 깃허브스타: 490, 라이선스: Apache License 2.0 <br>**
llm-d Router는 GAIE의 EPP를 실제로 구현한 대표 프로젝트로, 파드의 부하, KV 캐시와 프리픽스 캐시의 상태 그리고 요청의 우선순위를 보고 요청을 보낼 파드를 선택합니다. 2026년 10월 16일에 1.0.0 버전이 나왔고 최근 90일 동안 196명이 기여했으며 회사별 커밋 비중도 구글 15%, IBM 15%, 레드햇 13%(소속을 확인하지 못한 커밋 35%)로 과반을 차지하는 회사가 없습니다. 또한 GKE Inference Gateway 문서에는 llm-d Router를 기반으로 한다고 적혀 있고 AKS의 Application Gateway for Containers도 llm-d Router를 운영 환경용 EPP로 사용합니다. 그래서 아래에서 설명할 llm-d 스택 전체를 사용하지 않는 경우에도 llm-d Router만 따로 사용할 수 있다고 보고 이 칸에 두었습니다. 참고로 llm-d Router는 게이트웨이 없이 동작하는 Standalone 모드도 제공하지만 문서에는 게이트웨이 모드가 운영 환경을 위한 모드라고 적혀 있습니다.

**[vLLM Semantic Router](https://github.com/vllm-project/semantic-router) <kbd>유망</kbd> : 요청 내용에 따른 모델 선택, 깃허브스타: 6.6k, 라이선스: Apache License 2.0 <br>**
vLLM Semantic Router는 요청의 내용을 보고 어느 모델로 보낼지 선택하는 라우터로, GAIE와 llm-d Router 앞에서 동작하도록 구성할 수 있습니다. 최근 90일 동안 171명이 기여했지만 아직 v0.4.0이고 관리형 쿠버네티스의 지원을 찾지 못해서 유망 표시를 달고 선정 여부는 2028년 표준 아키텍처에서 다시 판단하기로 했습니다. 그림에서는 유망 표시를 단 도구를 선정한 도구보다 뒤에 두었기 때문에 llm-d Router의 오른쪽에 있습니다.<br>

### 학습과 MLOps
모델을 학습하거나 미세조정(fine-tuning)하고 그 실험과 결과를 관리하는 영역입니다. 2026년 표준 아키텍처에서는 MLOps 칸에 Kubeflow를 두었지만 Kubeflow는 AI 워크로드와 직접 연결된 도구라서 AI 장으로 옮겼고 AI 추론 인프라 띠의 왼쪽에 세로로 배치했습니다. 그리고 그때 링크했던 `kubeflow/kubeflow` 저장소는 2025년 11월에 마지막 구성 요소의 코드까지 제거되어서 지금은 안내용 저장소로만 남아 있고 실제 개발은 구성 요소별 저장소에서 진행되기 때문에 이번에는 Kubeflow를 하나로 묶어 그리지 않고 Kubeflow Trainer와 Kubeflow Pipelines를 따로 그렸습니다. 덧붙여 2026년 표준 아키텍처에서 Kubeflow의 기능으로 소개한 하이퍼파라미터 튜닝은 Katib이 담당했는데, 이 도구는 2026년 11월 1일에 더 이상 사용을 권고하지 않는 상태가 되어서 이번 그림에는 넣지 않았습니다. Katib 저장소에는 그 대신 Kubeflow Trainer의 OptimizationJob을 사용하라는 안내가 적혀 있는데, 이 기능은 아직 알파 단계라서 기능 게이트(feature gate)를 켜야 사용할 수 있습니다. 한편 학습 작업의 대기열과 팀별 할당량은 쿠버네티스 장의 작업 큐(Kueue)에서 관리하므로 그 칸의 설명을 함께 참고하시기 바랍니다.

**[Kubeflow Trainer](https://github.com/kubeflow/trainer) : 분산 학습과 미세조정, 깃허브스타: 2.3k, 라이선스: Apache License 2.0 <br>**
Kubeflow Trainer는 TrainJob과 TrainingRuntime을 결합해서 JobSet을 만들고 분산 학습이나 미세조정을 위한 파드를 실행합니다. 이때 만드는 JobSet은 쿠버네티스 SIG의 별도 프로젝트이지만 Kubeflow Trainer가 내부에서 사용하는 것이라 그림에는 따로 표시하지 않았습니다. 관리형 쿠버네티스 중에서는 OpenShift AI가 3.3 버전부터 Kubeflow Trainer를 정식으로 제공하고 있습니다. 그리고 쿠버네티스 AI 적합성 프로그램의 자동 시험에는 CRD를 사용하는 오퍼레이터가 웹훅과 리컨실(reconcile)까지 제대로 동작해야 통과하는 AI 오퍼레이터 항목(`robust_controller`)이 있는데, 이 항목에서 기본으로 사용하는 오퍼레이터도 Kubeflow Trainer입니다. 하지만 모든 CRD가 아직 `v1alpha1`이고 2.1부터 2.4 버전까지 마이너 버전마다 호환되지 않는 변경이 있었으며 OpenShift AI 3.5가 제공하는 버전(2.1.0)은 최신 버전(2.4.0)보다 마이너 버전이 3개 낮습니다. 그래도 앞에서 설명한 지원 현황을 보고 선정했습니다. 이렇게 호환되지 않는 변경이 이어졌던 만큼 버전을 올릴 때는 릴리스 노트를 꼭 확인하시기 바랍니다.

**[KubeRay](https://github.com/kuberay-project/kuberay) : 쿠버네티스용 Ray 오퍼레이터, 깃허브스타: 2.8k, 라이선스: Apache License 2.0 <br>**
KubeRay는 RayCluster, RayJob 그리고 RayService 같은 CRD로 Ray 클러스터를 쿠버네티스 파드로 실행합니다. 그중 RayJob은 Ray Train 같은 작업을 실행할 클러스터를 만들고 작업이 끝나면 그 클러스터를 지우도록 설정할 수도 있습니다. `ray.io/v1` API는 2023년 11월 7일 1.0 버전부터 지금까지 그대로 유지되고 있습니다. 관리형 쿠버네티스에서도 GKE는 Ray Operator 애드온으로, AKS는 관리형 확장(미리 보기)으로, OpenShift AI는 정식 기능으로 KubeRay를 제공합니다. 또한 2026년 10월 말을 기준으로 쿠버네티스 AI 적합성 프로그램의 `cncf/k8s-ai-conformance` 저장소에 제출된 41개 제품 가운데 18개 제품의 제출 자료에 AI 오퍼레이터 항목(`robust_controller`)의 근거로 KubeRay가 적혀 있습니다.

**[Kubeflow Pipelines](https://github.com/kubeflow/pipelines) : ML 워크플로, 깃허브스타: 4.3k, 라이선스: Apache License 2.0 <br>**
Kubeflow Pipelines는 데이터 준비, 학습 그리고 평가 같은 ML 작업의 순서를 파이프라인으로 정의하고 실행하는 도구이며 내부적으로 Argo Workflows를 사용합니다. 2020년 7월 20일에 1.0 버전이 나온 뒤 오래 사용되어 왔고 지금도 2.x 버전이 계속 릴리스되고 있습니다. OpenShift AI 3.5도 AI Pipelines라는 이름으로 이를 정식 제공합니다. 다만 Kubeflow Pipelines v1 지원은 Kubeflow 27.03 배포판에서 제거될 예정이므로 v1을 사용하고 있다면 v2로 전환할 준비를 미리 해 두시는 게 좋을 것 같습니다.

**[MLflow](https://github.com/mlflow/mlflow) <kbd>유망</kbd> : 실험 관리와 모델 레지스트리, 깃허브스타: 29k, 라이선스: Apache License 2.0 <br>**
MLflow는 실험 기록과 모델 레지스트리를 제공하는 도구로, 2019년 6월 1.0 버전부터 실험 관리에 널리 사용되고 있습니다. 2.x 후반 버전부터는 생성형 AI의 트레이스(trace)와 평가 기능이 더해졌고 3.x 버전에서 이 기능이 크게 넓어졌습니다. 관리형으로는 AWS의 SageMaker AI가 MLflow를 제공하고 마이크로소프트(Microsoft)의 Azure ML, 데이터브릭스(Databricks) 플랫폼 그리고 OpenShift AI 3.4 이후 버전에서도 MLflow를 사용할 수 있습니다. Kubeflow도 2026년 5월에 MLflow를 기본 실험 관리 도구로 삼는 제안인 KEP-897(Kubeflow Enhancement Proposal)을 받아들였습니다. 그러나 최근 90일 커밋의 약 48%가 데이터브릭스에서 나오고 있고 Kubeflow 연동은 아직 실험 단계이므로 유망 표시를 달아 두었고 그 연동이 어떻게 진행되는지 계속 확인해 볼 예정입니다.

### 추론 서빙
학습이 끝난 모델을 API로 제공하는 영역으로, 그림에는 모델 서빙 API인 KServe와 여러 파드에 걸친 분산 추론 스택인 llm-d를 두었고 자동 확장은 쿠버네티스 장의 KEDA를 이용하도록 연결했습니다.

**[KServe](https://github.com/kserve/kserve) : 모델 서빙 API, 깃허브스타: 6.3k, 라이선스: Apache License 2.0 <br>**
KServe는 쿠버네티스에서 모델을 서빙하기 위한 API이며 생성형 AI 모델은 LLMInferenceService라는 리소스로 배포하고 그 내부는 아래의 llm-d를 기반으로 동작합니다. OpenShift AI의 모델 서빙이 KServe를 기반으로 하고 있고 KServe 도입사 목록에는 블룸버그, 넷플릭스(Netflix), 엔비디아 그리고 테슬라(Tesla) 등이 운영 환경에서 사용하는 기업으로 등록되어 있습니다. 다만 아직 0.x 버전(v0.21.0)이고 LLMInferenceService는 `v1alpha2`이며 레드햇의 커밋 비중이 약 84%입니다. 그럼에도 운영 환경에서 사용한다고 밝힌 기업이 많아서 이 칸의 서빙 API로 선정했습니다.

**[llm-d](https://github.com/llm-d/llm-d) : 분산 추론 스택, 깃허브스타: 5.4k, 라이선스: Apache License 2.0 <br>**
llm-d는 vLLM과 경쟁하는 엔진이 아니라 vLLM을 엔진으로 사용하면서 그 앞뒤에 추론 라우터, prefill과 decode의 분리(P/D 분리), 계층형 KV 캐시, 멀티노드 배포 그리고 자동 확장을 더해서 검증된 구성으로 제공하는 스택입니다. 2026년 10월 20일에 1.0.0 버전이 나왔고 GKE의 Inference Gateway와 OpenShift AI에서는 정식으로 제공되고 있으며 AKS에서는 레드햇이 Red Hat AI Inference의 검증된 구성을 기술 미리 보기로 제공하고 있습니다. 사용 사례로는 테슬라가 운영 환경에서 사용하고 있고 구글은 Gemini 플랫폼의 운영 트래픽을 llm-d Router 기반의 GKE Inference Gateway로 처리해서 프리픽스 캐시 적중률을 35%에서 70%로 높였다고 공개했습니다. 다만 P/D 분리는 vLLM 문서에서도 아직 실험 기능으로 표시되어 있으므로 처음에는 라우팅과 캐시 기능부터 사용해 보시는 게 좋을 것 같습니다.

그리고 KServe(LLMInferenceService의 멀티노드 구성)와 llm-d는 하나의 모델을 여러 노드에 나누어 실행할 때 내부적으로 <b>[LeaderWorkerSet(LWS)](https://github.com/kubernetes-sigs/lws)</b>을 사용합니다. LeaderWorkerSet은 리더 파드와 워커 파드를 하나의 단위로 만들고 함께 늘리거나 다시 시작하도록 해 주는 쿠버네티스 SIG Apps의 프로젝트이고 API가 처음부터 `v1`이었으며 2026년 10월 16일에 1.0.0 버전이 나왔습니다. 엔비디아의 NIM이 멀티노드 배포에 LeaderWorkerSet을 사용하고 GKE와 EKS의 안내에도 포함되어 있어서 사실상 표준이라고 볼 수 있습니다. 하지만 대부분 KServe나 llm-d를 설치할 때 함께 설치되는 구성 요소라서 그림에서는 따로 그리지 않았습니다. 그래도 수백 GB에 이르는 모델을 여러 노드에 나누어 운영한다면 LeaderWorkerSet을 직접 다루게 되므로 이 부분은 꼭 기억해 두시기 바랍니다.

**이벤트 기반 파드 자동 확장: 쿠버네티스 장의 이벤트 기반 파드 자동 확장(KEDA)을 이용 <br>**
추론 서빙 프로젝트들도 자동 확장에 별도의 AI 전용 도구를 두기보다 KEDA를 사용하는 경우가 늘고 있습니다. 실제로 llm-d는 KEDA를 기본으로 하는 구성으로 바꾸었고 KServe도 LLM 서빙에 KEDA를 직접 설정할 수 있게 되었으며 AKS와 SageMaker HyperPod의 추론 확장 기능도 KEDA로 동작합니다. KEDA는 AI 워크로드가 아니어도 사용하는 도구라서 쿠버네티스 장에 두고 AI 장에서는 연결부로 표시했습니다. 각 프로젝트가 KEDA를 지원하게 된 과정은 쿠버네티스 장의 이벤트 기반 파드 자동 확장 설명에 자세히 적었습니다.

### 추론 엔진
모델의 가중치를 GPU 메모리에 적재하고 실제로 토큰을 생성하는 엔진입니다. 엔진 대부분이 OpenAI 호환 API를 제공하므로 위의 서빙과 라우팅은 같은 형식으로 요청을 보냅니다. 다만 관리형 쿠버네티스가 지원하는 엔진은 서로 다릅니다.

**[vLLM](https://github.com/vllm-project/vllm) : LLM 추론 엔진, 깃허브스타: 97.7k, 라이선스: Apache License 2.0 <br>**
2026년 표준 아키텍처에서 2026년 안에 LLM 서빙의 표준에 가깝게 vLLM이 사용될 가능성이 높다고 말씀드렸는데, 1년이 지난 지금도 그 판단은 그대로입니다. 관리형 쿠버네티스를 보면 vLLM은 GKE Inference Quickstart 문서에서 이름이 나오는 유일한 모델 서버이고 EKS 문서에서는 가장 먼저 권하는 엔진입니다. 또한 AKS의 KAITO가 지원하는 유일한 엔진이며 OpenShift AI의 서빙 런타임에도 포함되어 있습니다. 그리고 최근 90일 동안 1,296명이 기여했으며 엔비디아의 NIM을 비롯해 AMD, 인텔(Intel), AWS Trainium 그리고 Google TPU용으로 나온 추론 소프트웨어도 vLLM을 엔진으로 사용하고 있습니다. 다만 아직 0.x 버전이고 2주 정도마다 나오는 마이너 버전에 호환되지 않는 변경이 자주 포함되며 보안 권고도 많은 편이라서 버전을 고정하고 릴리스 노트를 확인하면서 올리시기 바랍니다.

**[SGLang](https://github.com/sgl-project/sglang) <kbd>유망</kbd> : LLM 추론 엔진, 깃허브스타: 39.2k, 라이선스: Apache License 2.0 <br>**
SGLang은 vLLM과 마찬가지로 OpenAI 호환 API를 제공하는 오픈 소스 추론 엔진이며 최근 90일 동안 843명이 기여했습니다. 도입 사례로는 링크드인(LinkedIn)이 추천 시스템에 SGLang을 적용했는데, 50개 항목을 한 번에 랭킹할 때 항목을 하나씩 채점하는 방식보다 지연 시간이 69% 줄었다고 공개했습니다. 또한 GKE 튜토리얼과 EKS 가이드에서도 사용할 수 있고 llm-d 1.0도 vLLM과 SGLang 모두에서 검증되었습니다. 하지만 AKS의 KAITO와 OpenShift AI에서는 아직 지원하지 않고 v0.5.x 버전이라서 기본 엔진은 vLLM으로 정하고 SGLang에는 유망 표시를 달았습니다.

### 모델 저장과 적재
LLM의 가중치는 수십에서 수백 GB에 이르기 때문에 컨테이너 이미지처럼 다루기가 쉽지 않습니다. 그래서 이 칸은 모델을 어떤 형식으로 패키징하고 보관할지, 저장소에서 GPU로 얼마나 빠르게 적재할지 그리고 여러 노드에 어떻게 나누어 전송할지에 따라 3개의 영역으로 나누었습니다.

**[ModelPack](https://github.com/modelpack/model-spec) <kbd>유망</kbd> : 패키징과 보관, 깃허브스타: 242, 라이선스: Apache License 2.0 + 쿠버네티스 장의 컨테이너 레지스트리(하버)를 이용 <br>**
ModelPack은 모델 가중치를 OCI 아티팩트로 패키징하는 형식을 정한 규격이며 이 형식으로 패키징하면 컨테이너 이미지와 같은 방식으로 모델을 레지스트리에 보관하고 배포할 수 있습니다. 하버(Harbor)는 2.13 버전부터 AI 모델 아티팩트를 따로 인식하고 2.14 버전부터 모델 아티팩트를 노드에 미리 받아 두는 기능(preheat)을 지원하기 때문에 쿠버네티스 장의 하버를 그대로 이용하도록 레지스트리 연결부로 표시했습니다. 또한 Dragonfly, KitOps, Docker Model Runner 그리고 CRI-O 등도 같은 형식을 지원합니다. 그러나 ModelPack은 아직 정식 릴리스가 없고 최근 90일 동안 규격 저장소에 병합된 변경은 문서 수정 1건뿐이었으며 하버를 모델 저장소로 사용한다고 공개한 회사도 찾지 못했습니다. 그리고 쿠버네티스 장의 컨테이너 런타임인 컨테이너디는 아직 일반 OCI 아티팩트를 이미지 볼륨으로 마운트하지 못합니다. 이런 점들을 보면 모델을 OCI 아티팩트로 다루는 방식은 아직 널리 사용되는 단계가 아니라고 판단해서 ModelPack은 유망 표시를 단 채로 그림에 두었습니다.

**[Model Streamer](https://github.com/dsx-ai-factory/model-streamer) : 가중치 적재, 깃허브스타: 415, 라이선스: Apache License 2.0 <br>**
Model Streamer는 S3, GCS 그리고 Azure Blob 같은 객체 저장소에서 safetensors 파일을 여러 스레드로 동시에 읽어서 GPU로 바로 적재하는 로더입니다. 이 로더는 별도의 구성 요소를 설치하지 않고 vLLM과 SGLang의 로드 형식(`runai_streamer`)으로 사용할 수 있으며 GKE, EKS 문서와 AKS 블로그에도 모두 이 방식이 소개되어 있어서 이 칸의 도구로 선정했지만 회사가 밝힌 운영 사례는 아직 찾지 못했습니다. 또한 아직 1.0 버전 이전(0.17.3)이고 커밋의 약 95%가 엔비디아와 런에이아이(Run:ai)에서 나오고 있습니다. 참고로 이 프로젝트는 2026년 9월에 Run:ai Model Streamer에서 지금의 이름으로 바뀌었습니다.

**[Dragonfly](https://github.com/dragonflyoss/dragonfly) <kbd>유망</kbd> : 모델 파일 분산 전송, 깃허브스타: 3.4k, 라이선스: Apache License 2.0 <br>**
Dragonfly는 노드끼리 이미지와 파일을 P2P로 나누어 전송하는 도구이며 같은 모델을 많은 노드가 동시에 받을 때 저장소의 부담을 줄일 수 있습니다. Hugging Face(`hf://`)와 ModelScope(`modelscope://`)에서 직접 모델을 받는 기능과 하버의 preheat 기능을 지원하고 앤트 그룹(Ant Group), 알리바바(Alibaba) 그리고 데이터독(Datadog) 등이 사용 기업으로 소개되어 있습니다. 하지만 2개의 저장소(dragonfly, client) 모두 최근 90일 커밋의 70~80%를 한 사람이 내고 있고 GKE, EKS, AKS 그리고 OpenShift의 문서에서는 아직 Dragonfly를 다룬 내용을 찾지 못했기 때문에 유망 표시를 달고 선정할지는 조금 더 지켜본 뒤에 정하기로 했습니다. 다만 대규모 클러스터에서 모델을 배포하는 시간이 길어진다면 검토해 보시면 좋을 것 같습니다.

### LLM과 에이전트 관측가능성 <kbd>유망</kbd>
LLM과 에이전트 관측가능성은 LLM 호출과 에이전트의 실행 과정을 트레이스로 기록하고 평가하는 칸으로, AI 추론 인프라와 에이전틱 AI 플랫폼이 함께 사용하기 때문에 쿠버네티스 장으로 이어지는 맨 아래 칸 바로 위에 가로로 두었습니다. 이 칸에서 메트릭과 트레이스를 수집하는 파이프라인과 가속기 메트릭은 쿠버네티스 장의 구성을 그대로 이용하고 AI 장에는 LLM과 에이전트의 트레이스를 저장하고 분석하는 도구를 더했습니다. 그런데 이 영역에서는 2026년에만 Langfuse, Arize, Traceloop, Galileo 그리고 Helicone 등이 다른 회사에 인수되었습니다. 이렇게 변화가 많은 상황을 2026년 표준 아키텍처에서 Gateway API 구현체의 선정을 2027년으로 미루었던 때와 비슷하다고 보고 칸과 도구는 모두 그리되 칸 이름 옆에 유망 표시를 달았습니다.

**관측가능성: 쿠버네티스 장의 관측가능성 파이프라인(프로메테우스, 오픈텔레메트리)을 이용 <br>**
쿠버네티스 AI 적합성 프로그램에서는 가속기 메트릭과 AI 서비스 메트릭이 필수 항목인데, cncf/k8s-ai-conformance 저장소에 제출된 41개 제품 중에서 AI 서비스 메트릭에 프로메테우스(Prometheus)를 사용한 제품이 24개였습니다. 그리고 많은 LLM 관측 도구와 vLLM, llm-d 같은 서빙 도구가 OTLP(OpenTelemetry Protocol)로 트레이스를 주고받습니다. 다만 오픈텔레메트리의 생성형 AI 시맨틱 규약(GenAI semantic conventions)은 아직 개발(Development) 단계이고 안정 버전의 일정도 정해지지 않았으며 OpenInference라는 다른 규약도 함께 사용되고 있어서 규약의 이름은 그림에 적지 않고 설명으로만 다루었습니다.

**가속기 관리: 쿠버네티스 장의 가속기 관리(DCGM Exporter)를 이용 <br>**
GPU 메트릭을 수집하는 DCGM(Data Center GPU Manager) Exporter는 쿠버네티스 장의 NVIDIA GPU Operator가 함께 설치하며 가속기 메트릭 항목에서는 23개 제품이 DCGM Exporter를 사용했습니다. GKE, EKS 그리고 AKS도 모두 관리형 기능으로 DCGM 메트릭을 수집할 수 있기 때문에 이 부분은 새로운 도구를 더하지 않고 쿠버네티스 장의 구성을 이용하는 것으로 표시했습니다.

**[Langfuse](https://github.com/langfuse/langfuse) : LLM과 에이전트 트레이스, 깃허브스타: 38k, 라이선스: MIT(엔터프라이즈 기능 제외) <br>**
Langfuse는 LLM 호출과 에이전트의 트레이스를 저장하고 평가와 프롬프트 관리까지 함께 제공하는 도구이며 직접 설치해서 사용할 수 있는 LLM 관측 도구 중에서는 사용자 층이 가장 두꺼운 편입니다. 하지만 2026년 1월 16일에 클릭하우스(ClickHouse)에 인수된 뒤 엔터프라이즈 라이선스가 적용되는 범위가 몇 차례 넓어졌고 직접 설치하는 v4는 클릭하우스 25.12 이상이 필요하고 다중 샤드를 지원하지 않습니다. 그리고 Langfuse가 공식으로 지원하는 클릭하우스 구성은 ClickHouse Cloud, BYOC 그리고 클릭하우스 쿠버네티스 오퍼레이터뿐이라서 쿠버네티스 장의 데이터 파이프라인에 있는 클릭하우스를 함께 사용하려면 이 조건에 맞는지 먼저 확인해야 합니다.<br>
이 밖에 앞에서 설명한 MLflow도 2.x 후반 버전부터 생성형 AI의 트레이스를 제공하지만 그림에서는 학습과 MLOps 칸에 두었습니다.

### 쿠버네티스 장으로 이어지는 칸
AI 장의 맨 아래 칸은 쿠버네티스 장으로 이어지는 칸으로, 왼쪽에는 AI 장의 제목을 두고 오른쪽에는 "AI 에이전트, 학습 그리고 추론에 사용하는"이라는 설명, 그 아래 줄의 쿠버네티스 장 제목, 쿠버네티스 아이콘 그리고 아래 방향의 꺾쇠를 두었습니다. 특히 학습과 추론이 함께 사용하는 가속기 관리(NVIDIA GPU Operator)와 작업 큐(Kueue), 추론 서빙의 규모를 조절하는 이벤트 기반 파드 자동 확장(KEDA) 그리고 에이전트 실행 환경이 이용하는 샌드박스 런타임은 이번에 쿠버네티스 장에 새로 추가한 칸이므로 [쿠버네티스 장 설명](../k8s/README.md)에서 함께 확인하시기 바랍니다.

<br>

에이전틱 AI 재단의 프로젝트를 한국어로 함께 공부하고 기여하는 커뮤니티로는 [Agentic AI Korea](https://agenticaikorea.org/)가 있습니다.

조 훈, 심근우, 문성주, 이성민 드림

- 조 훈: [GitHub](https://github.com/sysnet4admin), [LinkedIn](https://www.linkedin.com/in/hoonjo/), [YouTube](https://www.youtube.com/@kuberneteslab), [kuberneteslab.dev](https://kuberneteslab.dev/)
- 심근우: [GitHub](https://github.com/gnu-gnu), [LinkedIn](https://www.linkedin.com/in/gnu-shim/)
- 문성주: [GitHub](https://github.com/seongjumoon), [LinkedIn](https://www.linkedin.com/in/seongjuishere/)
- 이성민: [GitHub](https://github.com/sungmincs), [LinkedIn](https://www.linkedin.com/in/sungmincs/)
