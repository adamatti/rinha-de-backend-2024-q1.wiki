# Submission status
- [Node](https://github.com/adamatti/rinha-de-backend-2024-q1/tree/solucao/node): submitted
- [Bun](https://github.com/adamatti/rinha-de-backend-2024-q1/tree/solucao/bun): submitted
  - Blockers    
    - Unable to make bun works with less than 500mb of memory (the full limit of all architecture is 550mb)
    - Unable to make bun native work with `--platform linux/amd64` on Mac M1
- GoLang: not started
- Java Native: not started

# Old Blockers

- Docker hub doesn't accept two images on free tier
  - so now I am using [github for it](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)