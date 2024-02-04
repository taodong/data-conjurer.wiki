# Version v1.0.0 Performance
## Environment
* MC M2 8GB
* Temurin 21.0.1
## Test Result
| Network Person Count | Records Generated | Generation Seconds |
|----------------------|-------------------|-------------------|
| 10                   | 485               | 10                |
| 100                  | 4850              | 98                |
| 1000                 | 48500             | 961               |
| 10000                | 472500            | 9396              |
## Conclusion
1. Time cost presents a linear pattern when records number increased with the same complexity.
2. Ordered non circle index with linked value suffers higher collision rates at 10K level.