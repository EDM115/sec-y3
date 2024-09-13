# `sec-y3`
Third-year security/systems coursework, with a bit of everything : a notebook TP, a Rust sorting-comparison project, Docker/Maven Java work, intentionally vulnerable/fixed Dockerfile exercises, and a small Java microservice/load-testing setup with Nginx.  
The folder is intentionally heterogeneous. `comparaison_tris/` is a normal Cargo project, `TP2` and `TP4` lean into Docker Compose, and `TP3` is the most security-flavored one : it keeps "before" and "fixed" Dockerfiles, including examples like hardcoded secrets that are clearly there as teachable bad practice.  
For the Rust bit :
```bash
cd comparaison_tris
cargo run
```
For the Docker TPs, read the Dockerfiles before building them. That is especially true for `TP3`, where some files are intentionally insecure.
