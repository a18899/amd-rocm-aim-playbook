# amd-rocm-aim-playbook
amd-rocm-aim-playbook
# AMD ROCm + AIM Playbook

Notes on serving openai/gpt-oss-20b with the AMD Inference Microservice (AIM) container on AMD GPUs.

## Requirements
- AMD Instinct GPU with ROCm driver (e.g. MI300X) or an AMD Developer Cloud GPU droplet
- Docker configured with AMD GPU device access

## Start the container
docker run -d --name gpt-oss-20b \
  --device=/dev/kfd --device=/dev/dri \
  -p 8000:8000 \
  amdenterpriseai/aim-openai-gpt-oss-20b:0.11.1

## Verify the service
curl http://localhost:8000/v1/models
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"openai/gpt-oss-20b","messages":[{"role":"user","content":"Hello"}]}'

## Connect an AI agent (WorkBuddy) as a custom model
- Base URL: http://<host-ip>:8000/v1
- API Key: none required for local endpoint
- Model name: openai/gpt-oss-20b
- Type: Custom / OpenAI Compatible

## Notes
- The API is OpenAI-compatible (/v1/chat/completions).
- The model ID includes the openai/ prefix as reported by /v1/models.
- This is a work-in-progress learning project.
