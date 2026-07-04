# Youssef Ben Arous

DevOps engineer in training, currently building observability and incident-intelligence tooling for a fintech payments platform. Based in Tunis.

## What I'm working on

I'm finishing my degree in Computer Engineering at ESPRIT, and for my final-year internship I'm building **Monetique Eye** at Monetique Tunisie — a monitoring and root-cause analysis platform for their interbank payment systems. It's the kind of project where things actually break in production and you have to figure out why, fast.

Concretely, that's meant:

- Building dashboards for application and infrastructure health with React, Prometheus, and the ELK stack
- Writing a root-cause intelligence engine in Java/Spring that correlates signals across services to point at the actual source of an incident, not just the symptom
- Setting up log lifecycle management in Elasticsearch (hot/warm/cold/delete tiers, automated with Ansible) so we're not paying to store noise forever
- Adding runtime security monitoring with Falco, including custom detection rules for our containers
- Documenting the system architecture properly, so the next person doesn't have to reverse-engineer it

Outside of that, I've run three Kubernetes clusters from scratch with kubeadm, using Argo CD for GitOps deployments and Velero for backups — mostly to force myself to understand what happens under the hood instead of just trusting a managed control plane.

## What I'm good at

**Comfortable with:** Docker, Kubernetes, Jenkins, Ansible, Prometheus, Grafana, ELK, Java/Spring, React

**Learning right now:** AWS (working toward hands-on production use and an EKS migration), Terraform, OpenTelemetry

I'd rather be genuinely solid at a smaller list than a shallow "expert" in everything — the list above is what I'd actually trust myself to debug at 2am.

## A project worth looking at

**Monetique Eye — Root Cause Intelligence Engine**
The core of my internship project. Diagnoses infrastructure incidents by correlating metrics and logs instead of relying on someone manually piecing it together from five different dashboards.

## GitHub activity

![Youssef's GitHub stats](https://github-readme-stats.vercel.app/api?username=youssefba10&show_icons=true&count_private=true&hide_border=true)

## Get in touch

I'm currently looking for a DevOps or SRE role in Grand Tunis. If you want to talk shop, or if you're hiring:

- Email: youssefbenarous@gmail.com
- LinkedIn: [linkedin.com/in/youssef-ben-arous-5190aa23a](https://linkedin.com/in/youssef-ben-arous-5190aa23a)
