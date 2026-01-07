Google Drive - secret files - https://drive.google.com/drive/folders/1M8WCE3i4FGNXZ1uMWLwcyquWPW4AF9pN  
TerraForm Cloud - state files for infra - https://app.terraform.io/app/inference-bros/workspaces  
CloudFlare - DNS management for inferencebros.com - https://dash.cloudflare.com/f159b7db29dec75259ced7d4ad1c4a18/inferencebros.com/dns/records  
Domain management - TODO
Slack - comms and alerts - https://inferencebros.slack.com/  

All hosted services in k3s are using Dex IdP. You all have your own IdP credentials.  
URLs: serviceName.locationName.inferencebros.com  
  
Example for local:  
https://grafana.local.inferencebros.com

Examples for Stalpeni:  
https://grafana.stalpeni.inferencebros.com - monitoring and alerting software  
https://headlamp.stalpeni.inferencebros.com - k3s management  
https://longhorn.stalpeni.inferencebros.com - PVC management  