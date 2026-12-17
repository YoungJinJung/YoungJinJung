# Hi, I'm Youngjin Jung (zerone) 👋

**Platform Engineer at LinqAlpha · Kubernetes Agent Sandbox & OpenSandbox contributor**

I build open-source tools for deploying services on AWS, investigating rollouts, and running AI agents on Kubernetes.

**Start here** → [Watch the 60-second EKS sandbox demo](https://github.com/YoungJinJung/agent-sandbox-on-eks/blob/HEAD/demo/media/AWS_Community_Day_2026_demo_v18.mp4) or [explore the architecture](https://github.com/YoungJinJung/agent-sandbox-on-eks/blob/HEAD/docs/architecture.md).

## What I'm building

| Project | What you can do with it |
| --- | --- |
| [Unic](https://github.com/DevopsArtFactory/unic) | Investigate AWS deployments from your terminal or connect an AI agent through read-only MCP tools. |
| [Agent Sandbox on EKS](https://github.com/YoungJinJung/agent-sandbox-on-eks) | Run MCP tools in disposable sandboxes and test which network destinations they can reach. |
| [Tenet](https://github.com/DevopsArtFactory/tenet) | Manage ECS deployments across AWS accounts from Git and track rollout progress. |
| [Spotter](https://github.com/spotter-agent/spotter) | Monitor coding agents as they work and catch mistakes early. |

## Open-source contributions

### [Kubernetes SIGs · Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox/pulls?q=is%3Apr+author%3AYoungJinJung+is%3Amerged)

I added file metadata support to [sandboxd](https://github.com/kubernetes-sigs/agent-sandbox/pull/2269) and the [TypeScript SDK](https://github.com/kubernetes-sigs/agent-sandbox/pull/2292), and [isolated gateway tokens per sandbox](https://github.com/kubernetes-sigs/agent-sandbox/pull/2263) in the OpenClaw example.

### [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox/pulls?q=is%3Apr+author%3AYoungJinJung+is%3Amerged)

I improved how `execd` validates requests and reports errors. It now rejects [timeouts that overflow Go’s time.Duration](https://github.com/opensandbox-group/OpenSandbox/pull/3693), returns HTTP 400 for [invalid terminal working directories](https://github.com/opensandbox-group/OpenSandbox/pull/3681), and reports [uploads to a directory](https://github.com/opensandbox-group/OpenSandbox/pull/3553) as client errors in isolated sessions.

More contributions → [Goployer](https://github.com/DevopsArtFactory/goployer/pulls?q=is%3Apr+author%3AYoungJinJung)

## Talks & writing · 한국어

- [Agent Sandbox와 Amazon EKS로 만드는 격리형 AI 도구 실행 환경](https://github.com/YoungJinJung/agent-sandbox-on-eks) · AWS Community Day
- [Terraform State는 안전한가요? State에 Secrets을 남기지 않는 방법](https://zerone-code.tistory.com/20)
- [AWS Summit Seoul 2024 세션 발표 Postmortem](https://zerone-code.tistory.com/15)

**Tools I use** · Go · Kubernetes · AWS · Terraform · Python · TypeScript

[Read my engineering blog →](https://zerone-code.tistory.com/)

<!-- [![committers.top badge](https://user-badge.committers.top/south_korea_public/YoungJinJung.svg)](https://user-badge.committers.top/south_korea_public/YoungJinJung) -->
