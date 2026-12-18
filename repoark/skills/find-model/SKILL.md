---
name: find-model
description: Find an AI model in the Repoark model library and get its download address and security scan result. Use when the person asks for a model, a GGUF file, an embedding model, or a model that fits on a phone.
---

# Find an AI model in Repoark

1. Call `find_model` with words from the request, for example "coder gguf" or "embed".
2. For each model, give the name, format, size, licence and the security scan result.
3. If the scan result is a warning, say so first: the file can run code when a tool such as `torch.load` opens it. Repoark does not block it. The person decides.
4. Give the download address. Apps sign in to it with the person's username and an access token.
