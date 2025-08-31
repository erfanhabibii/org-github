# Node Frontend Reusable Workflow (Angular/SPA)

Inputs:
- node_version (string): default 20.x
- package_manager (string): default npm
- workdir (string): default .
- build_cmd (string, required)
- test_cmd (string): optional
- containerize (boolean): default false
- dockerfile (string): default Dockerfile
- docker_context (string): default .
- image_name (string): default ghcr.io/${{ github.repository }}-frontend
- tags (string): default sha-${{ github.sha }}
- sbom (boolean): default true
