# DevOps Demo
Educational Flask / Jenkins / Docker lab. Use only in an isolated VM.
- GET / returns DevOps Demo.
- GET /health returns {"status":"ok"}.
- Test: python3 -m venv .venv; .venv/bin/pip install -r requirements.txt; .venv/bin/python -m pytest -q
- Jenkins: Pipeline script from SCM, branch */main, Jenkinsfile.
- Lab only: local image, fixed container name, Flask development server; no production deployment.
