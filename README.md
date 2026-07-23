# Agents Template

Claude and codex is available but codex is not working yet through login because it can't reach back. But you can use it through API and device code login.

## Running Claude and Codex

Run this on their respective folders
```
docker compose up -d
```

#### Log In

```
docker exec -it claude claude
# OR
docker exec -it codex codex
```

#### Try it

- It should not be able to reach local files
- Should be sandboxed inside permitted volumes only