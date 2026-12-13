# ObjectStorageBrowser Architecture

Web interface for browsing and managing S3-compatible storage (MinIO). It supports browsing buckets, uploading and downloading, and deleting objects and directories.

```
Vue 3 SPA (Pinia stores → repositories → Axios client)
   │  cookie/Bearer session
   ▼
Go API: middleware (CORS, headers, logging) → SSO auth.Require → handlers
   ├─ /api/buckets, /api/directory(/tree), /api/object, /api/user
   ├─ /login, /callback  (OAuth2/OIDC)      ├─ /docs (Swagger)   └─ /healthz
   ▼
object_store package ──► S3-compatible endpoint (MinIO)
```

- **Packaging:** one Dockerfile per tier, `compose.yaml` for local dev, and separate Helm charts for frontend and backend (ingress, HPA, service account, tests).
- **CI/CD:** GitHub Actions use path filters, so only the changed tier builds. `main` deploys to production and `dev` to staging. Dependabot and issue/PR templates are set up.

**Skills shown:** API design, cloud storage integration, SSO, Kubernetes/Helm, monorepo CI/CD with environment promotion.
