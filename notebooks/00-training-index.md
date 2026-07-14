# Kubernetes Team Training Notebook Series

Delivery mode: hands-on, instructor-led, kind cluster

## Sequence
1. 01-architecture.ipynb
2. 02-context-namespace.ipynb
3. 03-pods.ipynb
4. 04-deployments-replicasets.ipynb
5. 05-stateful-daemon-jobs.ipynb
6. 06-services-endpoints-dns.ipynb
7. 07-ingress.ipynb
8. 08-configmaps-secrets.ipynb
9. 09-storage.ipynb
10. 10-security-policy.ipynb
11. 11-autoscaling-reliability.ipynb
12. 12-observability-troubleshooting.ipynb
13. 13-helm-lifecycle.ipynb
14. 14-capstone.ipynb
15. 15-rolling-strategies.ipynb

## Team Facilitation Notes
- Start each session with objectives and expected production outcomes.
- Keep each lab namespace isolated and cleaned up.
- Use pause points for discussion: reliability, security, and operability trade-offs.
- Add organization-specific guardrails after each lab (policy, SLO, ownership).

## Prerequisites
- kind cluster running and reachable
- kubectl configured for current context
- helm installed for notebook 13
- metrics server recommended for autoscaling labs
