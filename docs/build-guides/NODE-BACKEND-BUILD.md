# Node Backend Reusable Workflow (Strapi/Node)

Inputs:
- node_version (string): default 20.x
- workdir (string): default .
- install_cmd (string): default npm ci
- build_cmd (string): default npm run build
- test_cmd (string): optional
- containerize (boolean): default false
- dockerfile (string): default Dockerfile
- docker_context (string): default .
- image_name (string): default ghcr.io/${{ github.repository }}-backend
- tags (string): default sha-${{ github.sha }}
- sbom (boolean): default true
