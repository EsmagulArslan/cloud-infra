# cloud-infra — Kod Yazım Planı

**Derinlik · 02 · ~3 hafta (opsiyonel-ileri)**

Capstone'u kodla deploy et ve ölçekle. Capstone çalışır hale geldikten sonra başla.

## Kurulum
```bash
# terraform + kubectl + minikube/kind kurulu olmalı
cd terraform && terraform init
```

## Hafta 1 — Terraform (IaC)
1. `terraform/providers.tf` — seçtiğin bulut (AWS/GCP/DigitalOcean) provider'ı.
2. `main.tf` — temel kaynaklar: VM/network veya yönetilen DB.
3. `variables.tf` + `outputs.tf`; `plan/apply/destroy` döngüsü.
4. Remote state (S3/GCS backend).

## Hafta 2 — Kubernetes
1. `k8s/deployment.yaml`'i tamamla (image registry'den).
2. `k8s/service.yaml` + `ingress.yaml`.
3. `configmap.yaml` / `secret` ile yapılandırma.
4. `kubectl apply -f k8s/`; minikube'de çalışsın; HPA ile ölçekle.

## Hafta 3 — İzleme
1. `monitoring/` — Prometheus (backend'e `/metrics`), scrape config.
2. Grafana panosu: istek/sn, p95 gecikme, hata oranı.
3. Basit alert kuralı (hata oranı > %5).

## Anahtar kavramlar
IaC · declarative config · pod/service/ingress · container registry · observability

## Bitiş kontrolü
- [ ] terraform apply altyapıyı kuruyor
- [ ] capstone K8s üzerinde
- [ ] Grafana'da canlı metrik

## Kaynaklar
**Terraform — Getting Started** · **kubernetes.io/docs/tutorials** · "Kubernetes Up & Running"
