# .NET Reusable Workflow (Build/Test/Package)

Inputs:
- dotnet_version (string): default 8.0.x
- solution_path (string, required)
- test (boolean): default true
- coverage (boolean): default true
- publish (boolean): default false
- publish_output (string): default out
- containerize (boolean): default false
- dockerfile (string): default Dockerfile
- docker_context (string): default .
- image_name (string): default ghcr.io/${{ github.repository }}-dotnet
- tags (string): default sha-${{ github.sha }}
- sbom (boolean): default true
