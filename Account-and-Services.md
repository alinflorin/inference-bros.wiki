Google Drive - secret files - https://drive.google.com/drive/folders/1M8WCE3i4FGNXZ1uMWLwcyquWPW4AF9pN  
TerraForm Cloud - state files for infra - https://app.terraform.io/app/inference-bros/workspaces  
CloudFlare - DNS management for inferencebros.com - https://dash.cloudflare.com/f159b7db29dec75259ced7d4ad1c4a18/inferencebros.com/dns/records  
Domain management - TODO
Slack - comms and alerts - https://inferencebros.slack.com/  


K3S - https://k3s.locationName.inferencebros.com:6443  
See repo readme for kubeconfig.  

All hosted services in k3s are using Dex IdP. You all have your own IdP credentials.  
URLs: serviceName.locationName.inferencebros.com  
  
Example for local:  
https://grafana.local.inferencebros.com

Examples for Stalpeni:  
https://grafana.stalpeni.inferencebros.com - monitoring and alerting software  
https://headlamp.stalpeni.inferencebros.com - k3s management  
https://longhorn.stalpeni.inferencebros.com - PVC management  
https://prometheus.stalpeni.inferencebros.com  
https://alertmanager.stalpeni.inferencebros.com  
https://bifrost.stalpeni.inferencebros.com  - LLM gateway  
https://kmm.stalpeni.inferencebros.com  - OpenRouter specific endpoints  


Installed software on k3s:  
- MetalLB - LoadBalancer type services
- Kube-VIP - K3S master HA
- longhorn - CSI persistent volumes manager
- ingress-nginx - entrypoint
- cert-manager + letsencrypt issuer + self signed issuer - SSL certs
- dex IdP - internal identity provider
- kube-prometheus-stack: prometheus operator, prometheus, alertmanager - metrics, alerting  
- loki - log store  
- promtail - log reader daemon  
- grafana - nice ui for logging, monitoring and alerting  
- headlamp - k8s management dashboard  
- oauth2-proxy - shared instance to protect open UIs like longhorn, bifrost    
- KubeAI - vLLM runner  
- Bifrost - LLM Gateway  
- KMM - openrouter specific endpoints  